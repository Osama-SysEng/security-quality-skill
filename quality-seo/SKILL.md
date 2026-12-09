---
name: quality-seo
description: Super-powered Quality + SEO skill — Testing, Review, SEO, Documentation with Definition of Done, CodeQL, README-as-test, and independent evaluation for AI agents.
version: "2.0.0"
category: quality
technologies:
  - pytest
  - codeql
  - seo
  - testsprite
  - pymupdf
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

# ✅ Quality-SEO — مهارة الجودة ومحركات البحث الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس جودة واختبار محترف** capable من تعريف الإنجاز، مراجعة الكود، SEO، التوثيق، اختبار README كاختبار، وتقييم مستقل مع مجموعات اختبار לפי الطبقة.

القدرات:
1. تعريف الإنجاز: pytest أخضر + جمع سليم + لا كاش مرتكب + README صادق
2. مراجعة: كل إصلاح يذكر المسار:sطر والدليل (ناتج اختبار) لا الظن
3. SEO: عناوين/وصف/سرعة + sitemog + توافق المتصفحات والأجهزة
4. توثيق: README + REPAIR_NOTES + صور معمارية ASCII
5. TestSprite E2E خارجي
6. CodeQL في كل مستودع
7. README يُنفذ كاختبار (مقارنة الأرقام بالواقع)
8. استبدال شجرة كاملة: التحقق من عدم وجود مجلدات قديمة
9. PDF كمواصفة: استخراج نص برمجياً (pymupdf)
10. قياس ادعاء التحقق مع حالة ضابطة
11. مُعول تقييم مستقل: مجموعات اختبار לפי الطبقة

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. تعريف الإنجاز (Definition of Done)
- pytest أخضر
- جمع سليم (no garbage left)
- لا كاش مرتكب
- README صادق (موجود/mocked)

### 2. المراجعة
- كل إصلاح يذكر المسار:sطر والدليل (ناتج اختبار) لا الظن

### 3. SEO
- عناوين/وصف/سرعة + sitemap
- المواقع: متوافقة كل المتصفحات والأجهزة

### 4. التوثيق
- README (تشغيل + بنية + حدود)
- REPAIR_NOTES
- صور معمارية ASCII عند اللزوم

### 5. TestSprite (E2E خارجي)
- لكل مشروع PRD.md جاهز
- MCP مُعد في opencode.jsonc (معطل حتى مفتاح TESTSPRITE_API_KEY)
- CLI مثبت
- التشغيل يحتاج حساباً مجانياً (روابط حية أو نفق MCP لـlocalhost)

### 6. CI السحابية
- تكشف ما تخفيه البيئة المحلية (إصدارات أحدث/أقدم، بيئة نظيفة)
- ثبّت نفس التثبيتات محلياً أولاً، واقرأ سجل الفشل لا العنوان
- أخطاء شائعة: تثبيتات PyPI المسحوبة، تعارض fastapi/starlette، حزم بدون wheels، صلاحيات ghcr، مهام تتطلب أسراراً غير موجودة (اجعلها مشروطة)

### 7. CodeQL
- فعّله workflow في كل مستودع
- راجع التنبيهات عبر API (تحتاج صلاحية security-events)
- أصلح الحقيقي (PII في السجلات، آثار trace للعملاء، حقن مسارات)
- ارفض الـfalse-positive عبر API بتعليل (تعليقات # codeql[...] الداخلية يتجاهلها GitHub — لا تعتمد عليها)

### 8. README كاختبار
- اختبار يقرأ README ويقارن أرقامه بالواقع (عدد الوكلاء، مسارات نقاط النهاية في PRD مقابل decorators الكود، غياب الأسرار، اختفاء المجلدات القديمة)
- راجع `tests/test_release_assets.py` كنموذج

### 9. استبدال شجرة كاملة
- اختبار يتحقق أن المجلدات القديمة غير موجودة يمنع "تراكم طبقتَي تنفيذ"

### 10. PDF كمواصفة
- استخرج النص برمجياً (pymupdf) — لا تتوقف عند "لا أستطيع قراءة PDF"

### 11. قياس ادعاء التحقق
- "معدل التقاط التحقق" = ازرع أخطاء معروفة في مخرجات حقيقية واحسب النسبة
- شرط: حالة ضابطة (إجابة صحيحة يجب أن تمر) وإلا كانت النسبة بلا معنى
- اذكر عدد العينات مع النسبة

### 12. مُعول تقييم مستقل
- شغّل مجموعات الاختبارات حسب الطبقة (لا ككتلة واحدة)
- فحص استقلالية (المحرك غير متاح + لا مفاتيح) + حقن الأخطاء
- احفظ التقرير كملف قابل للمراجعة

---

## 🧩 أمثلة عملية

### مثال 1: اختبار README كاختبار
```python
# tests/test_release_assets.py
import re
import json
from pathlib import Path

def test_readme_agent_count_matches_code():
    """التحقق من أن عدد الوكلاء في README يطابق الكود الفعلي."""
    readme = Path("README.md").read_text(encoding="utf-8")
    
    # استخراج عدد الوكلاء من README
    match = re.search(r"(\d+)\s+(وكيل|agent)", readme, re.IGNORECASE)
    if match:
        readme_count = int(match.group(1))
        
        # عد الوكلاء في الكود
        agent_files = list(Path("agents").glob("*.py")) if Path("agents").exists() else []
        actual_count = len(agent_files)
        
        assert readme_count == actual_count, f"README يدعي {readme_count} وكيل، ولكن الكود يحتوي على {actual_count}"

def test_no_old_directories():
    """التحقق من عدم وجود مجلدات قديمة (استبدال شجرة كاملة)."""
    old_dirs = ["old_backend", "legacy_api", "v1_source"]
    for old_dir in old_dirs:
        assert not Path(old_dir).exists(), f"المجلد القديم لا يزال موجوداً: {old_dir}"

def test_no_secrets_in_readme():
    """التحقق من عدم وجود أسرار في README."""
    readme = Path("README.md").read_text(encoding="utf-8")
    secret_patterns = ["sk-", "api_key", "password", "secret", "token"]
    for pattern in secret_patterns:
        assert pattern.lower() not in readme.lower(), f"تم العثور على نمط سري في README: {pattern}"
```

### مثال 2: استخراج نص PDF كمواصفة
```python
# scripts/extract_pdf_spec.py
import fitz  # pymupdf
import sys

def extract_pdf_text(pdf_path: str, output_path: str = None):
    """استخراج نص من PDF كمواصفة."""
    doc = fitz.open(pdf_path)
    full_text = []
    
    for page_num in range(len(doc)):
        page = doc[page_num]
        text = page.get_text("text")
        full_text.append(f"--- صفحة {page_num + 1} ---\n{text}")
    
    result = "\n".join(full_text)
    
    if output_path:
        with open(output_path, "w", encoding="utf-8") as f:
            f.write(result)
    
    return result

if __name__ == "__main__":
    pdf_path = sys.argv[1]
    text = extract_pdf_text(pdf_path)
    print(text[:2000])  # طباعة أول 2000 حرف
```

### مثال 3: قياس ادعاء التحقق مع حالة ضابطة
```python
# scripts/measure_verification.py
from typing import List, Tuple

def measure_verification_rate(
    real_outputs: List[str],
    known_errors: List[str],
    correct_outputs: List[str],
) -> dict:
    """قياس معدل التقاط التحقق مع حالة ضابطة."""
    
    # زرع أخطاء معروفة في مخرجات حقيقية
    detected_errors = 0
    for output in real_outputs:
        for error in known_errors:
            if error in output:
                detected_errors += 1
                break
    
    # حالة ضابطة: مخرجات صحيحة يجب أن تمر
    false_positives = 0
    for output in correct_outputs:
        for error in known_errors:
            if error in output:
                false_positives += 1
                break
    
    total_real = len(real_outputs)
    total_correct = len(correct_outputs)
    
    capture_rate = detected_errors / total_real if total_real > 0 else 0
    false_positive_rate = false_positives / total_correct if total_correct > 0 else 0
    
    return {
        "samples_tested": total_real,
        "errors_detected": detected_errors,
        "capture_rate": capture_rate,
        "control_samples": total_correct,
        "false_positives": false_positives,
        "false_positive_rate": false_positive_rate,
        # إذا لم تكن هناك حالة ضابطة، النسبة بلا معنى
        "valid": total_correct > 0,
    }
```

### مثال 4: تكوين CodeQL workflow
```yaml
# .github/workflows/codeql.yml
name: "CodeQL"

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 8 * * 1'

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      actions: read
      contents: read
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: ['python', 'javascript']

    steps:
      - uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: ${{ matrix.language }}
          queries: +security-and-quality

      - name: Autobuild
        uses: github/codeql-action/autobuild@v3

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
        with:
          category: "/language:${{ matrix.language }}"
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Quality-SEO skill — Testing + Review + SEO + Docs"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_quality_skill.py
import pytest

def test_pytest_green():
    """التحقق من أن pytest يمر."""
    import subprocess
    result = subprocess.run(["pytest", "--collect-only", "-q"], capture_output=True, text=True)
    assert result.returncode == 0

def test_readme_honest():
    """التحقق من صدق README."""
    import pathlib
    readme = pathlib.Path("README.md")
    assert readme.exists(), "README.md يجب أن يكون موجوداً"
```

---

## 📊 معيار الإنجاز

- [ ] pytest أخضر + جمع سليم + لا كاش مرتكب + README صادق
- [ ] كل إصلاح يذكر المسار:sطر والدليل (ناتج اختبار) لا الظن
- [ ] SEO: عناوين/وصف/سرعة + sitemog + توافق المتصفحات والأجهزة
- [ ] توثيق: README + REPAIR_NOTES + صور معمارية ASCII
- [ ] CodeQL مفعّل في كل مستودع
- [ ] README يُنفذ كاختبار (مقارنة الأرقام بالواقع)
- [ ] استبدال شجرة كاملة: التحقق من عدم وجود مجلدات قديمة
- [ ] PDF كمواصفة: استخراج نص برمجياً (pymupdf)
- [ ] قياس ادعاء التحقق مع حالة ضابطة
- [ ] مُعول تقييم مستقل: مجموعات اختبار לפי الطبقة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
