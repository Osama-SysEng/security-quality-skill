---
name: security
description: Super-powered security skill — Secrets management, JWT/RBAC, CodeQL review, privacy, and secure coding rules for AI agents.
version: "2.0.0"
category: security
technologies:
  - jwt
  - rbac
  - bcrypt
  - aes-256
  - tls
  - codeql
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

# 🔒 Security — مهارة الأمان الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **خبير أمان سيبراني** capable من إدارة الأسرار، مصادقة JWT/RBAC، مراجعة الكود بـ CodeQL، حماية الخصوصية، وكتابة كود آمن من الثغرات الشائعة.

القدرات:
1. إدارة الأسرار (لا أسرار في الكود أو README أو .env.example)
2. كشف دوري للتسريبات (sk-|api[_-]?key|secret|password)
3. تشفير AES-256 للبيانات الحساسة، bcrypt للكلمات، TLS إجباري إنتاجياً
4. عقلية CodeQL: مراجعة كل مدخل (SQLi/XSS/SSRF/IDOR)
5. تبعيات آمنة مع requirements-security
6. أقل صلاحية لقواعد البيانات ونظام الملفات

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. الأسرار (Secrets)
- لا أسرار في الكود أو README أو `.env.example` — `CHANGE-ME` فقط (راجع درس تسريب sk-aisa)
- متغيرات البيئة للأسرار فقط

### 2. كشف دوري للتسريبات
- ابحث `sk-|api[_-]?key|secret|password` قبل أي نشر
- دوّر أي مفتاح تسرّب فوراً

### 3. التشفير
- AES-256 للبيانات الحساسة
- bcrypt لكلمات المرور
- TLS إجباري إنتاجياً
- نسخ احتياطي آلي + اختبار استعادة

### 4. عقلية CodeQL
- راجع كل مدخل (SQLi/XSS/SSRF/IDOR)
- تبعيات بـ `requirements-security`
- أقل صلاحية DB/FS (حاويات read_only)

---

## 🧩 أمثلة عملية

### مثال 1: إعدادات آمنة مع Pydantic
```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    SECRET_KEY: str = "CHANGE-ME"
    DATABASE_URL: str = "CHANGE-ME"
    REDIS_URL: str = "CHANGE-ME"
    API_KEY: str = "CHANGE-ME"
    ENCRYPTION_KEY: str = "CHANGE-ME"  # AES-256 key

    model_config = {"env_file": ".env", "env_file_encoding": "utf-8"}

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

### مثال 2: تشفير AES-256 للبيانات الحساسة
```python
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64
import os

class EncryptionService:
    def __init__(self, password: str, salt: bytes = None):
        self.password = password.encode()
        self.salt = salt or os.urandom(16)
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=self.salt,
            iterations=480000,
        )
        key = base64.urlsafe_b64encode(kdf.derive(self.password))
        self.cipher = Fernet(key)
    
    def encrypt(self, data: str) -> str:
        return self.cipher.encrypt(data.encode()).decode()
    
    def decrypt(self, token: str) -> str:
        return self.cipher.decrypt(token.encode()).decode()

# استخدام
enc = EncryptionService(os.getenv("ENCRYPTION_KEY", "CHANGE-ME"))
encrypted = enc.encrypt("بيانات حساسة")
decrypted = enc.decrypt(encrypted)
assert decrypted == "بيانات حساسة"
```

### مثال 3: JWT مع RBAC وأقل مبدأ صلاحية
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt
from datetime import datetime, timedelta, timezone

security = HTTPBearer()

SECRET_KEY = "CHANGE-ME"  # من .env فقط
ALGORITHM = "HS256"

def create_token(data: dict, expires_delta: timedelta = None):
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + (expires_delta or timedelta(minutes=30))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)):
    try:
        payload = jwt.decode(credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str = payload.get("sub")
        role: str = payload.get("role", "user")
        if user_id is None:
            raise HTTPException(status_code=401, detail="Invalid token")
        return {"user_id": user_id, "role": role}
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

def require_role(required_role: str):
    def role_checker(current_user: dict = Depends(verify_token)):
        if current_user["role"] != required_role and current_user["role"] != "admin":
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return current_user
    return role_checker
```

### مثال 4: كشف الأسرار المسربة (Pre-commit/CI)
```python
# scripts/scan_secrets.py
import re
import sys
import os

SECRET_PATTERNS = [
    r"sk-[a-zA-Z0-9]{20,}",  # OpenAI keys
    r"api[_-]?key[\"']?\s*[:=]\s*[\"'][^\"']{8,}[\"']",  # API keys
    r"secret[\"']?\s*[:=]\s*[\"'][^\"']{8,}[\"']",  # Secrets
    r"password[\"']?\s*[:=]\s*[\"'][^\"']{6,}[\"']",  # Passwords
    r"token[\"']?\s*[:=]\s*[\"'][^\"']{10,}[\"']",  # Tokens
]

def scan_file(filepath: str) -> list:
    findings = []
    with open(filepath, "r", encoding="utf-8", errors="ignore") as f:
        for i, line in enumerate(f, 1):
            for pattern in SECRET_PATTERNS:
                if re.search(pattern, line, re.IGNORECASE):
                    findings.append({
                        "file": filepath,
                        "line": i,
                        "pattern": pattern,
                        "content": line.strip()[:100],
                    })
    return findings

def scan_directory(directory: str) -> list:
    all_findings = []
    for root, dirs, files in os.walk(directory):
        dirs[:] = [d for d in dirs if d not in {".git", "__pycache__", "node_modules"}]
        for file in files:
            if file.endswith((".py", ".js", ".ts", ".jsx", ".tsx", ".json", ".yaml", ".yml", ".env")):
                all_findings.extend(scan_file(os.path.join(root, file)))
    return all_findings

if __name__ == "__main__":
    findings = scan_directory(sys.argv[1] if len(sys.argv) > 1 else ".")
    if findings:
        print("⚠️  تحذير: تم العثور على أسرار محتملة في الكود:")
        for f in findings:
            print(f"  {f['file']}:{f['line']} - {f['content']}")
        sys.exit(1)
    print("✅ لم يتم العثور على أسرار في الكود.")
    sys.exit(0)
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Security skill — Secrets + JWT/RBAC + CodeQL + Privacy"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_security_skill.py
import pytest

def test_no_secrets_in_code():
    """التحقق من عدم وجود أسرار في الكود."""
    import subprocess
    result = subprocess.run(["python", "scripts/scan_secrets.py", "."], capture_output=True, text=True)
    assert result.returncode == 0, f"سيcrets found: {result.stdout}"

def test_encryption_roundtrip():
    """التقق من تشفير وفك تشفير البيانات."""
    from app.core.security import EncryptionService
    enc = EncryptionService("test-password-123")
    original = "بيان سري"
    encrypted = enc.encrypt(original)
    decrypted = enc.decrypt(encrypted)
    assert decrypted == original
    assert encrypted != original
```

---

## 📊 معيار الإنجاز

- [ ] لا أسرار في الكود أو README أو `.env.example`
- [ ] كشف دوري للتسريبات قبل النشر
- [ ] AES-256 للبيانات الحساسة + bcrypt للكلمات + TLS إنتاجياً
- [ ] مراجعة كل مدخل (SQLi/XSS/SSRF/IDOR)
- [ ] تبعيات بـ `requirements-security`
- [ ] أقل صلاحية DB/FS
- [ ] نسخ احتياطي آلي + اختبار استعادة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
