# MentPy + Pennylane MBQC Environment Setup

이 문서는 **MentPy 기반 MBQC 시뮬레이션을 안정적으로 실행하기 위한 환경 세팅 방법**을 정리한 README입니다.  
(MentPy + PennylaneSimulator + numpy-dm / pennylane backend 검증 완료 조합)

---

## 1. 핵심 요약 (중요)

MentPy는 최신 Python / NumPy / PennyLane 환경과 **호환되지 않습니다**.  
반드시 **버전이 고정된 환경**에서 실행해야 합니다.

> ❗ 아래 조합은 실제로 실행 검증된 **유일하게 안정적인 세트**입니다.

---

## 2. 권장 환경

### Python

- **Python 3.10.x**  
  (권장: 3.10.9 ~ 3.10.13)

> Python 3.11 이상에서는 Pennylane + autoray + autograd 호환 문제가 발생합니다.

---

## 3. 가상환경 생성

```bash
python3.10 -m venv venv_mentpy
source venv_mentpy/bin/activate
```

확인:
```bash
python --version
# Python 3.10.x
```

---

## 4. 패키지 설치 (⚠️ 순서 중요)

### 4.1 기본 도구 업데이트

```bash
pip install --upgrade pip setuptools wheel
```

---

### 4.2 핵심 수치 라이브러리

```bash
pip install numpy==1.23.5
pip install scipy==1.10.1
```

- NumPy ≥ 2.0 → **MentPy / Pennylane 완전 비호환**

---

### 4.3 Pennylane 스택 (버전 고정 필수)

```bash
pip install pennylane==0.30.0
pip install pennylane-lightning==0.31.0
```

---

### 4.4 autoray (🔥 가장 중요한 포인트)

```bash
pip install autoray==0.5.2
```

- PennyLane 0.30.0은 `autoray.autoray.NumpyMimic`을 **직접 사용**
- autoray ≥ 0.6 에서 해당 클래스 제거됨 → import 단계에서 crash

---

### 4.5 MBQC 필수 수학 라이브러리

```bash
pip install galois==0.3.5
```

- MentPy의 flow / GF(2) 선형대수 계산에 **필수**

---

### 4.6 그래프 및 시각화

```bash
pip install networkx==2.8.8
pip install matplotlib==3.7.2
```

- networkx 3.x → MentPy draw / graph API 비호환

---

### 4.7 MentPy 설치 (의존성 차단)

```bash
pip install mentpy==0.1.0a15 --no-deps
```

> MentPy의 dependency metadata가 부정확하므로 **반드시 `--no-deps` 사용**

---

## 5. 최종 설치 스크립트 (복사해서 사용)

```bash
pip install --upgrade pip setuptools wheel

pip install numpy==1.23.5 scipy==1.10.1
pip install autoray==0.5.2
pip install pennylane==0.30.0 pennylane-lightning==0.31.0
pip install galois==0.3.5
pip install networkx==2.8.8 matplotlib==3.7.2
pip install mentpy==0.1.0a15 --no-deps
```

---

## 6. 설치 검증 (필수)

아래 셀을 **가장 먼저 실행**해서 환경이 깨지지 않았는지 확인하세요.

```python
import numpy as np
import scipy
import autoray
import pennylane as qml
import galois
import networkx as nx
import mentpy as mp

print("numpy:", np.__version__)
print("scipy:", scipy.__version__)
print("autoray:", autoray.__version__)
print("pennylane:", qml.__version__)
print("galois:", galois.__version__)
print("networkx:", nx.__version__)
print("mentpy:", mp.__version__)
```

기대 출력 예:
```
numpy: 1.23.5
scipy: 1.10.1
autoray: 0.5.2
pennylane: 0.30.0
galois: 0.3.5
networkx: 2.8.8
mentpy: 0.1.0a15
```

---

## 7. 주의사항 (중요)

- ❌ 패키지 개별 업데이트 금지 (`pip install -U ...` 하지 말 것)
- ❌ Python 버전 업그레이드 금지
- ❌ NumPy 2.x 설치 금지

MentPy는 **연구용 프레임워크**이며, 최신 생태계를 고려하지 않습니다.

---

## 8. 권장 운영 방식

- 이 가상환경은 **MentPy 전용으로 고정**
- 프로젝트에 함께 보관:
  - `venv_mbqc/`
  - `README.md` (본 문서)
  - `requirements_frozen.txt`

---

## 9. 참고

- MentPy GitHub: https://github.com/luis-mantilla/mentpy
- PennyLane Docs (v0.30): https://docs.pennylane.ai/en/stable/

---

> 이 환경 세팅 이후에는  
> **MBQC 모델 / PennylaneSimulator / density matrix 해석**에만 집중하면 됩니다.

