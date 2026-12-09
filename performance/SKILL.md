---
name: performance
description: Super-powered performance skill — Latency, Compression, Self-learning with p95 budgets, load testing, Prometheus/Grafana monitoring for AI agents.
version: "2.0.0"
category: performance
technologies:
  - redis
  - prometheus
  - grafana
  - loadtesting
  - gzip
  - brotli
  - webp
  - avif
agent_compatible:
  - OpenCode
  - Claude-Code
  - Cline
  - Hermes-agent
permissions_needed:
  - edit
  - shell
  - read
---

# ⚡ Performance — مهارة الأداء الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس أداء محترف** capable من تحسين سرعة الاستجابة، الضغط، والتعلم الذاتي مع ميزانيات تأخير، اختبارات تحميل، ومراقبة Prometheus/Grafana.

القدرات:
1. ميزانية تأخير: p95 < 300ms للقراءة، < 1s للكتابة
2. قياس بـ loadtests قبل الادعاء
3. أدوات: فهارس مركبة، pagination/keyset، كاش Redis بTTL، ضغط gzip/brotli، صور WebP/AVIF، تحميل كسول
4. تعلم ذاتي: حلقة Measure→Adapt مع سجل تجارب وrollback لكل تكيف
5. مراقبة: Prometheus/Grafana + تنبيهات انحدار الأداء في CI

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. ميزانية الأداء
- p95 < 300ms للقراءة
- p95 < 1s للكتابة
- قس بـloadtests قبل الادعاء (راجع درس Engineer/loadtests)

### 2. أدوات التحسين
- فهارس مركبة (composite indexes)
- pagination/keyset (لا offset pagination للبيانات الكبيرة)
- كاش Redis بTTL
- ضغط gzip/brotli
- صور WebP/AVIF
- تحميل كسول (lazy loading)

### 3. التعلم الذاتي
- حلقة Measure→Adapt (راجع درس Allamni intelligence loop)
- سجل تجارب + rollback لكل تكيف

### 4. المراقبة
- Prometheus/Grafana
- تنبيهات انحدار الأداء في CI

---

## 🧩 أمثلة عملية

### مثال 1: كاش Redis مع TTL
```python
import redis
import json
import hashlib
from functools import wraps
from typing import Any, Callable, Optional

class CacheService:
    def __init__(self, host: str = "localhost", port: int = 6379, default_ttl: int = 300):
        self.redis = redis.Redis(host=host, port=port, decode_responses=True)
        self.default_ttl = default_ttl
    
    def _make_key(self, prefix: str, *args, **kwargs) -> str:
        key_data = f"{prefix}:{args}:{sorted(kwargs.items())}"
        return hashlib.sha256(key_data.encode()).hexdigest()[:32]
    
    def get(self, key: str) -> Optional[Any]:
        value = self.redis.get(key)
        if value:
            return json.loads(value)
        return None
    
    def set(self, key: str, data: Any, ttl: int = None) -> bool:
        ttl = ttl or self.default_ttl
        return self.redis.setex(key, ttl, json.dumps(data, ensure_ascii=False))
    
    def cached(self, prefix: str, ttl: int = None):
        """ديكوريتور للتخزين المؤقت."""
        def decorator(func: Callable):
            @wraps(func)
            def wrapper(*args, **kwargs):
                cache_key = self._make_key(prefix, *args, **kwargs)
                cached = self.get(cache_key)
                if cached is not None:
                    return cached
                result = func(*args, **kwargs)
                self.set(cache_key, result, ttl=ttl)
                return result
            return wrapper
        return decorator

# استخدام
cache = CacheService(default_ttl=300)

@cache.cached("user_profile", ttl=600)
def get_user_profile(user_id: int) -> dict:
    # استعلام قاعدة البيانات (يُخزن في الكاش بعد المرة الأولى)
    return {"id": user_id, "name": "Osama", "role": "admin"}
```

### مثال 2: measuring latency with Prometheus
```python
from prometheus_client import Histogram, Counter, Gauge, generate_latest
from time import time
from functools import wraps
from typing import Callable

# تعريف المقاييس
REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint', 'status'],
    buckets=[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0],
)

REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status'],
)

ACTIVE_REQUESTS = Gauge(
    'http_requests_active',
    'Active HTTP requests',
)

def track_latency(func: Callable) -> Callable:
    """ديكوريتور لتتبع زمن الاستجابة."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        method = kwargs.get('method', 'GET')
        endpoint = kwargs.get('endpoint', 'unknown')
        start = time()
        ACTIVE_REQUESTS.inc()
        try:
            result = func(*args, **kwargs)
            status = getattr(result, 'status_code', 200)
            REQUEST_LATENCY.labels(method=method, endpoint=endpoint, status=status).observe(time() - start)
            REQUEST_COUNT.labels(method=method, endpoint=endpoint, status=status).inc()
            return result
        finally:
            ACTIVE_REQUESTS.dec()
    return wrapper

def get_metrics() -> str:
    """إرجاع مقاييس Prometheus."""
    return generate_latest().decode('utf-8')
```

### مثال 3: ميزانية الأداء مع loadtest
```python
# scripts/loadtest.py
import asyncio
import aiohttp
import time
import statistics
from typing import List

async def loadtest(url: str, concurrency: int = 50, total_requests: int = 500):
    """اختبار تحميل لقياس p95 latency."""
    semaphore = asyncio.Semaphore(concurrency)
    latencies: List[float] = []
    errors = 0
    
    async def make_request(session: aiohttp.ClientSession):
        async with semaphore:
            start = time.perf_counter()
            try:
                async with session.get(url) as response:
                    await response.read()
                    latency = time.perf_counter() - start
                    latencies.append(latency)
            except Exception:
                nonlocal errors
                errors += 1
    
    async with aiohttp.ClientSession() as session:
        tasks = [make_request(session) for _ in range(total_requests)]
        await asyncio.gather(*tasks)
    
    if latencies:
        p50 = statistics.median(latencies)
        p95 = sorted(latencies)[int(len(latencies) * 0.95)]
        p99 = sorted(latencies)[int(len(latencies) * 0.99)]
        avg = statistics.mean(latencies)
    else:
        p50 = p95 = p99 = avg = 0
    
    return {
        "total_requests": total_requests,
        "successful": len(latencies),
        "errors": errors,
        "avg_latency_ms": round(avg * 1000, 2),
        "p50_latency_ms": round(p50 * 1000, 2),
        "p95_latency_ms": round(p95 * 1000, 2),
        "p99_latency_ms": round(p99 * 1000, 2),
        "meets_budget_read": p95 < 0.3,  # p95 < 300ms للقراءة
        "meets_budget_write": p95 < 1.0,  # p95 < 1s للكتابة
    }

# تشغيل
# asyncio.run(loadtest("http://localhost:8000/health"))
```

### مثال 4: حلقة التعلم الذاتي Measure→Adapt
```python
class AdaptiveOptimizer:
    def __init__(self):
        self.experiments = []
        self.current_config = {}
    
    def measure(self, metric_name: str, value: float):
        """قياس مقياس أداء."""
        self.experiments.append({
            "metric": metric_name,
            "value": value,
            "timestamp": time.time(),
            "config": self.current_config.copy(),
        })
    
    def adapt(self, threshold: float = 0.3):
        """تكيف بناءً على القياسات."""
        if not self.experiments:
            return
        
        latest = self.experiments[-1]
        if latest["metric"] == "p95_latency_ms" and latest["value"] > threshold * 1000:
            # الأداء سيئ — قم بالتكيف
            self.current_config["cache_ttl"] = min(self.current_config.get("cache_ttl", 300) * 2, 3600)
            self.current_config["worker_count"] = min(self.current_config.get("worker_count", 4) + 1, 16)
            self._rollback_point = self.current_config.copy()
    
    def rollback(self):
        """العودة للConfiguration السابقة."""
        if hasattr(self, '_rollback_point'):
            self.current_config = self._rollback_point.copy()
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Performance skill — Latency + Compression + Self-learning"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_performance_skill.py
import pytest

def test_latency_budget():
    """التحقق من ميزانية التأخير."""
    assert p95_read_budget_ms == 300
    assert p95_write_budget_ms == 1000

def test_cache_ttl():
    """التحقق من أن كاش له TTL."""
    cache = CacheService(default_ttl=300)
    assert cache.default_ttl == 300
```

---

## 📊 معيار الإنجاز

- [ ] p95 < 300ms للقراءة، < 1s للكتابة (مقاس بـ loadtests)
- [ ] فهارس مركبة + pagination/keyset
- [ ] كاش Redis بTTL
- [ ] ضغط gzip/brotli + صور WebP/AVIF
- [ ] تحميل كسول (lazy loading)
- [ ] حلقة Measure→Adapt مع سجل تجارب وrollback
- [ ] Prometheus/Grafana مع تنبيهات انحدار الأداء في CI

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
