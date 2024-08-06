
# 🐍 Python 프로젝트 코드 컨벤션 가이드 ✨

## 🎯 목표

- 명확하고 일관성 있는 코드 작성으로 협업 효율성 증대
- 가독성 높은 코드 유지 및 관리 용이성 확보
- 자동화 도구를 활용한 코드 스타일 관리

## 💡 코드 스타일 규칙

### 1. 네이밍 컨벤션 🔠

| 종류 | 규칙 | 예시 |
|------|------|------|
| 변수, 함수, 인스턴스 | camelCase | userName, getUserData() |
| 함수명 | 동사 + 명사 | calculateTotal(), validateInput() |
| 클래스, 생성자 | PascalCase | UserData, ShoppingCart |
| 상수 | UPPER_SNAKE_CASE | MAX_ATTEMPTS, API_ENDPOINT |

### 2. 들여쓰기 및 공백 📏

- **들여쓰기:** 탭(Tab) 사용 (스페이스 4칸도 허용)
- **공백:**
  - 연산자 주변, 쉼표 뒤에 공백 추가
  - 콜론(:) 뒤에 공백 추가 (단, 슬라이싱 제외)
  - 함수 정의 시 괄호 앞뒤에 공백 없음

```python
# 좋은 예시
if x > 0:
    result = x + 5
else:
    result = 0

def calculate_average(numbers):
    return sum(numbers) / len(numbers)
```

### 3. 줄 바꿈 ⏎

- **최대 줄 길이:** 120자 (PEP 8 권장)
- **한 줄에 여러 문장 작성 지양**
- **괄호 안에서 줄 바꿈 허용**

```python
# 좋은 예시
result = (first_value + second_value - third_value) * fourth_value
```

### 4. 주석 📝

- **한 줄 주석:** # 사용
- **여러 줄 주석:** """ """ 사용
- **주석 내용:**
  - 모든 함수와 클래스에 docstring 작성
  - 복잡한 로직, 중요한 변수 설명
  - 외부 라이브러리 사용 시 참고 자료 링크 추가

```python
def calculate_average(numbers):
    """
    주어진 숫자 리스트의 평균값을 계산합니다.

    Args:
        numbers: 숫자 리스트

    Returns:
        평균값 (float)
    """
    total = sum(numbers)
    return total / len(numbers)
```
