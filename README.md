# [내일배움캠프 언리얼5기] 디자인 패턴, 재귀 함수, 정렬

## 학습 키워드

>## 디자인 패턴

>## 재귀 함수

>## 정렬

## 학습 내용

## 디자인 패턴

개발 시 반복적으로 등장하는 문제를 해결하기 위한 일반화된 솔루션을 디자인 패턴이라 정의합니다.

개발자들이 구현을 하면서 많이 고민하는 문제를 정리해서 만든 패턴입니다.

### 디자인 패턴의 구분

>### 생성 패턴

새로운 것을 만들어내는 방법과 관련된 패턴입니다.

공장에서 물건을 틀에 찍어내듯이 프로그래밍에서 객체를 만들때 관련된 패턴입니다.

이 중 싱글톤 패턴에 대해 이야기할 예정입니다.

>### 구조 패턴

여러 부품을 어떻게 조립하고 연결하는 방법에 대한 패턴입니다.

여러 개의 객체들의 구조를 어떻게 구성할지가 이 패턴의 주 관심사입니다.

이 중에서 데코레이터 패턴에 대해 이야기할 예정입니다.

>### 행동 패턴

부품이 서로 어떻게 상호작용할지에 대한 패턴입니다.

특정 객체가 변할 때 다른 객체들에 이 상태를 어떻게 전달하는지 탐구합니다.

이 중 옵저버 패턴에 대해 이야기할 예정입니댜.

### 생성 패턴 : 싱글톤 패턴

어떻게 하면 내가 만든 프로그램에서 객체가 하마나 존재 하도록 구현할 수 있을까?

```cpp

#include <iostream>
using namespace std;

class Airplane {
private:
    static Airplane* instance; // 유일한 비행기 객체를 가리킬 정적 포인터
    int positionX;             // 비행기의 X 위치
    int positionY;             // 비행기의 Y 위치

    // private 생성자: 외부에서 객체 생성 금지
    Airplane() : positionX(0), positionY(0) {
        cout << "Airplane Created at (" << positionX << ", " << positionY << ")" << endl;
    }

public:
    // 복사 생성자와 대입 연산자를 삭제하여 복사 방지
    Airplane(const Airplane&) = delete;
    Airplane& operator=(const Airplane&) = delete;

    // 정적 메서드: 유일한 비행기 인스턴스를 반환
    static Airplane* getInstance() {
        if (instance == nullptr) {
            instance = new Airplane();
        }
        return instance;
    }

    // 비행기 위치 이동
    void move(int deltaX, int deltaY) {
        positionX += deltaX;
        positionY += deltaY;
        cout << "Airplane moved to (" << positionX << ", " << positionY << ")" << endl;
    }

    // 현재 위치 출력
    void getPosition() const {
        cout << "Airplane Position: (" << positionX << ", " << positionY << ")" << endl;
    }
};

// 정적 멤버 초기화
Airplane* Airplane::instance = nullptr;

// 메인 함수 (사용 예시)
int main() {
    // 유일한 비행기 인스턴스를 가져옴
    Airplane* airplane = Airplane::getInstance();
    airplane->move(10, 20);  // 비행기 이동
    airplane->getPosition();

    // 또 다른 요청도 같은 인스턴스를 반환
    Airplane* sameAirplane = Airplane::getInstance();
    sameAirplane->move(-5, 10); // 비행기 이동
    sameAirplane->getPosition();

    return 0;
}
````
			- 객체를 복사하거나 대체하는 모든 방법을 사전에 제거
			- 포인터는 오로지 하나의 인스턴스만 참조할 수 있음.


### 구조 패턴 : 데코레이 패턴

어떻게 하면 객체의 상태를 동적으로 업데이트 할 수 있을꺄?

```cpp

#include <iostream>
#include <string>

using namespace std;

// **추상 컴포넌트 (Component): Pizza**
// - 피자 객체의 기본 구조를 정의하는 인터페이스입니다.
// - 모든 피자는 이름(`getName`)과 가격(`getPrice`)을 가져야 합니다.
class Pizza {
public:
    virtual ~Pizza() {}
    virtual string getName() const = 0;  // 피자의 이름 반환
    virtual double getPrice() const = 0; // 피자의 가격 반환
};

// **구체 컴포넌트 (Concrete Component): BasicPizza**
// - 기본 피자 클래스입니다.
// - 피자의 기본 베이스(이름과 가격)를 구현합니다.
class BasicPizza : public Pizza {
public:
    string getName() const {
        return "Basic Pizza"; // 기본 피자의 이름
    }
    double getPrice() const {
        return 5.0; // 기본 피자의 가격
    }
};

// **데코레이터 추상 클래스 (Decorator): PizzaDecorator**
// - 기존 피자의 기능을 확장하기 위한 데코레이터의 기본 구조를 정의합니다.
// - 내부적으로 `Pizza` 객체를 감싸며, 이름과 가격에 추가적인 기능을 제공합니다.
class PizzaDecorator : public Pizza {
protected:
    Pizza* pizza; // 기존의 피자 객체를 참조합니다.
public:
    // 데코레이터는 피자 객체를 받아서 감쌉니다.
    PizzaDecorator(Pizza* p) : pizza(p) {}
    
    // 소멸자에서 내부 피자 객체를 삭제합니다.
    virtual ~PizzaDecorator() {
        delete pizza;
    }
};

// **구체 데코레이터 (Concrete Decorators): Cheese, Pepperoni, Olive**
// - 각각의 토핑 데코레이터는 `PizzaDecorator`를 상속받아 이름과 가격을 확장합니다.

// 치즈 토핑 데코레이터
class CheeseDecorator : public PizzaDecorator {
public:
    CheeseDecorator(Pizza* p) : PizzaDecorator(p) {}
    string getName() const {
        // 기존 피자의 이름에 " + Cheese"를 추가
        return pizza->getName() + " + Cheese";
    }
    double getPrice() const {
        // 기존 피자의 가격에 치즈 추가 비용 1.5를 더함
        return pizza->getPrice() + 1.5;
    }
};

// 페퍼로니 토핑 데코레이터
class PepperoniDecorator : public PizzaDecorator {
public:
    PepperoniDecorator(Pizza* p) : PizzaDecorator(p) {}
    string getName() const {
        // 기존 피자의 이름에 " + Pepperoni"를 추가
        return pizza->getName() + " + Pepperoni";
    }
    double getPrice() const {
        // 기존 피자의 가격에 페퍼로니 추가 비용 2.0을 더함
        return pizza->getPrice() + 2.0;
    }
};

// 올리브 토핑 데코레이터
class OliveDecorator : public PizzaDecorator {
public:
    OliveDecorator(Pizza* p) : PizzaDecorator(p) {}
    string getName() const {
        // 기존 피자의 이름에 " + Olive"를 추가
        return pizza->getName() + " + Olive";
    }
    double getPrice() const {
        // 기존 피자의 가격에 올리브 추가 비용 0.7을 더함
        return pizza->getPrice() + 0.7;
    }
};

// **클라이언트 코드**
// - 피자와 데코레이터를 조합하여 최종 피자를 생성하고, 정보를 출력합니다.
int main() {
    // 1. 기본 피자를 생성합니다.
    Pizza* pizza = new BasicPizza();

    // 2. 치즈 토핑을 추가합니다.
    pizza = new CheeseDecorator(pizza);

    // 3. 페퍼로니 토핑을 추가합니다.
    pizza = new PepperoniDecorator(pizza);

    // 4. 올리브 토핑을 추가합니다.
    pizza = new OliveDecorator(pizza);

    // 5. 최종 피자 정보 출력
    cout << "Pizza: " << pizza->getName() << endl; // 피자의 이름 출력
    cout << "Price: $" << pizza->getPrice() << endl; // 피자의 가격 출력

    // 6. 메모리 해제
    delete pizza;

    return 0;
}

```

### 행동 패턴 : 옵저버 패턴

어떻게 하면 객체의 값이 변하는걸 확인할 수 있을까?

```cpp

#include <iostream>
#include <vector>
#include <string>
using namespace std;

// Observer 인터페이스
// - Observer 패턴에서 상태 변화를 알림받는 객체들의 공통 인터페이스
// - Observer들은 이 인터페이스를 구현하여 `update` 메서드를 통해 데이터를 전달받음
class Observer {
public:
    virtual ~Observer() = default;               // 가상 소멸자
    virtual void update(int data) = 0;           // 데이터 업데이트 메서드 (순수 가상 함수)
};

// Subject 클래스 (엑셀 시트 역할)
// - 데이터의 상태 변화를 관리하며, 모든 등록된 Observer들에게 변경 사항을 알림
class ExcelSheet {
private:
    vector<Observer*> observers;                 // Observer들을 저장하는 리스트
    int data;                                    // 현재 데이터 상태

public:
    ExcelSheet() : data(0) {}                    // 생성자: 초기 데이터 값은 0

    // Observer 등록 메서드
    // - 새로운 Observer를 등록하여 변경 사항 알림을 받을 수 있도록 추가
    void attach(Observer* observer) {
        observers.push_back(observer);
    }

    // 데이터 변경 알림 메서드
    // - 등록된 모든 Observer들의 `update` 메서드를 호출하여 데이터 변경 사항을 알림
    void notify() {
        for (Observer* observer : observers) {
            observer->update(data);              // 각 Observer에게 데이터를 전달
        }
    }

    // 데이터 설정 메서드
    // - 데이터를 변경하고 변경 사항을 모든 Observer에게 알림
    void setData(int newData) {
        data = newData;                          // 새로운 데이터로 갱신
        cout << "ExcelSheet: Data updated to " << data << endl;
        notify();                                // Observer들에게 알림
    }
};

// 구체적인 Observer 클래스: BarChart (막대 차트)
// - 데이터를 막대 그래프로 표현
class BarChart : public Observer {
public:
    void update(int data) {                      // 데이터 업데이트 시 호출됨
        cout << "BarChart: Displaying data as vertical bars: ";
        for (int i = 0; i < data; ++i) {
            cout << "|";                         // 데이터 값만큼 막대 출력
        }
        cout << " (" << data << ")" << endl;
    }
};

// 구체적인 Observer 클래스: LineChart (라인 차트)
// - 데이터를 선형 그래프로 표현
class LineChart : public Observer {
public:
    void update(int data) {                      // 데이터 업데이트 시 호출됨
        cout << "LineChart: Plotting data as a line: ";
        for (int i = 0; i < data; ++i) {
            cout << "-";                         // 데이터 값만큼 선 출력
        }
        cout << " (" << data << ")" << endl;
    }
};

// 구체적인 Observer 클래스: PieChart (파이 차트)
// - 데이터를 파이 그래프로 표현
class PieChart : public Observer {
public:
    void update(int data) {                      // 데이터 업데이트 시 호출됨
        cout << "PieChart: Displaying data as a pie chart slice: ";
        cout << "Pie [" << data << "%]" << endl; // 데이터 값 출력 (가정: % 비율로 표현)
    }
};

// 메인 함수
int main() {
    // Subject 생성
    ExcelSheet excelSheet;                       // 데이터를 관리하는 엑셀 시트 객체 생성

    // Observer 객체 생성 (각 차트 객체)
    BarChart* barChart = new BarChart();         // 막대 차트 생성
    LineChart* lineChart = new LineChart();      // 라인 차트 생성
    PieChart* pieChart = new PieChart();         // 파이 차트 생성

    // Observer 등록
    // - 각 차트(Observer)를 엑셀 시트(Subject)에 등록
    excelSheet.attach(barChart);
    excelSheet.attach(lineChart);
    excelSheet.attach(pieChart);

    // 데이터 변경 테스트
    // - 데이터를 변경하면 등록된 모든 Observer들이 알림을 받고 화면에 갱신
    excelSheet.setData(5);                       // 데이터 변경: 5
    excelSheet.setData(10);                      // 데이터 변경: 10

    // 메모리 해제
    // - 동적 할당된 Observer(차트) 객체 삭제
    delete barChart;
    delete lineChart;
    delete pieChart;

    return 0;
}

```

## 재귀 함수

재귀 함수란 함수가 실행 중에 자기 자신을 다시 호출하는 방식의 함수입니다.

재귀함수는 문제의 크기를 줄이면서 자기 자신을 호출하고, 

특정 조건이 충족되면 자기 자신을  호출하지 않고 함수를 종료해야합니다.

### 재귀 함수의 예시

재귀 함수를 구현할때는 다음과 같은 조건을 만족해야합니다.

1. 현재 문제는 저 작은 크기의 문제의 해를 이용해 해결해야한다.

2. 문제의 크기를 계속 줄이다가, 더 이상 줄일 수 없을 때 직접 해를 구한다.

>### 팩토리얼

```cpp

int Fact(int N) {
    if (N == 0 || N == 1) return 1; 
    return N * Fact(N - 1); 

int main() {
    int num = 5;
    cout << num << "! = " << Fact(num) << endl;
    return 0;
}
```
		- 종료 조건이 도달하기 전까지 계속 값을 곱한다.


### 재귀 함수 효율

대부분의 반복 작업은 반복문으로 구현할 수 있지만,

재귀를 사용하는것이 더 자연스럽거나 효율적인 경우 재귀 함수를 씁니다.

>### 1. 스택

함수의 호출 과정은 스택의 구조를 따릅니다.

가장 최근에 호출된 함수부터 가장 먼저 종료되는 LIFO(Last In First Out) 구조입니다.

즉, 스택 자료구조를 사용하지 않아도, 재귀 함수를 통해 스택 기반 알고리즘을 구현할 수 있습니다.

대표적인 예시로 깊이 우선 탐색이 재귀로 통해 구현하는 편입니다.

>### 2. 분할 정복

분할 정복 알고리즘은 문제를 작게 나누고 동일한 방법으로 해결한 뒤, 결과를 결합하여 전체 문제를 푸는 방식입니다.
 
분할 정복 알고리즘의 분할, 정복, 결합 3단계는 재귀 함수가 작동하는 방식과 유사합니다.

```cpp

#include <iostream>
#include <vector>
using namespace std;

// 그래프를 인접 리스트로 표현
vector<int> graph[9];
bool visited[9];

// DFS 함수 정의
void DFS(int node) {
    visited[node] = true;
    cout << node << ' ';
    for (int i = 0; i < graph[node].size(); i++) {
        int next = graph[node][i];
        if (!visited[next]) {
            DFS(next);
        }
    }
}

int main() {
    // 그래프 초기화
	......
    // DFS 실행
    DFS(1);

    return 0;
}
```

		- 깊이 우선 탐색 알고리즘

### 재귀 함수 사용시 주의점

함수는 호출할 때마다 메모리를 차지하게 됩니다.

재귀 함수는 자기 자신을 반복적으로 호출하므로 점점 더 많은 메모리를 차지하게 됩니다.

즉, 재귀 함수를 사용할 때는 함수가 과하게 호출되지 않도록 코드를 구현해야합니다.

### 메모이제이션

이러한 메모리 문제의 원인은 재귀 함수는 중복되는 함수 호출이 많습니다. 

그렇다면, 이런 중복 호출을 줄인다면 메모리를 적게 차지하게 됩니다.

이를 위해 메모이제이션 기법을 활용합니다.

메모이제이션은 이미 계산된 값은 추가적인 함수를 호출하지 않고 바로 반환하는 기법입니다.

```cpp

#include <iostream>
#include <vector>
using namespace std;

// 메모이제이션을 위한 배열 초기화
vector<int> memo(1000, -1);

// 피보나치 수열을 메모이제이션을 활용하여 재귀적으로 계산하는 함수
int fibo(int n) {
    if (n == 1 || n == 2) return 1;
    if (memo[n] != -1) return memo[n];
    memo[n] = fibo(n - 1) + fibo(n - 2);
    return memo[n];
}

int main() {
    int n = 10;
    cout << "fibo(" << n << ") = " << fibo(n) << endl;
    return 0;
}
```
		- 메모이제이션을 사용한 코드

### 재귀 함수와 반복문 비교

| 특성 | 재귀 함수 | 반복문 |
| --- | --- | --- |
| 정의 | 함수가 자기 자신을 호출하여 작업을 수행하는 방식입니다. | for, while 등의 제어 구조를 사용하여 작업을 반복 수행하는 방식입니다. |
| 메모리 사용 | 각 함수 호출 시 스택 메모리를 사용하며, 호출이 깊어지면 스택 오버플로우가 발생할 수 있습니다. | 스택 메모리를 사용하지 않으며, 일반적으로 메모리 사용이 효율적입니다. |
| 실행 속도 | 함수 호출과 복귀를 위한 컨텍스트 스위칭으로 인해 반복문보다 느릴 수 있습니다. | 함수 호출 없이 반복을 수행하므로 일반적으로 빠른 실행 속도를 가집니다. |
| 가독성 | 코드가 간결하고, 특히 알고리즘이 재귀적으로 표현되기에 자연스러운 경우 가독성이 높습니다. | 코드 길이가 길어질 수 있으며, 많은 변수를 사용하게 되어 가독성이 떨어질 수 있습니다. |
| 변수 사용 | 상태를 유지하기 위해 추가적인 변수를 사용하지 않아도 되어 코드가 간결해집니다. | 상태 유지를 위해 여러 변수를 사용해야 할 수 있어 코드가 복잡해질 수 있습니다. |
| 무한 반복 시 | 종료 조건을 잘못 설정하면 스택 오버플로우가 발생할 수 있습니다. | 종료 조건을 잘못 설정하면 CPU를 계속 사용하게 되어 시스템에 부하를 줄 수 있습니다. |

## 정렬

사용자가 정의한 순서대로 데이터를 나열하는 것을 의미합니다.

정렬을 하는 이유는 크게 2가지가 있습니다.

1. 원하는 값을 빨리 찾을 수 있습니다.

2. 정렬이 전제 조건인 알고리즘이 존재합니다.

### 삽입 정렬

정렬되지 않은 데이터를 이미 정렬된 부분 배열의 적절한 위치에

차례로 삽입하여 데이터를 정렬하는 알고리즘입니다.

삽입 정렬의 시간 복잡도는 O(N^2)입니다.

```cpp
 for j = 2 to A.length
     key = A[j]
     // A[j]를 정렬된 부분 배열 A[1..j-1]에 삽입한다.
     i = j - 1
     while i > 0 and A[i] > key
         A[i + 1] = A[i]
         i = i - 1
     A[i + 1] = key
```
		- 삽입 정렬의 의사 코드

### 병합 절렬

정렬되지 않은 데이터를 계속 반으로 나눈 후, 

작은 단위부터 정렬하며 병합해 나가는 방식의 알고리즘입니다.

병합 정렬의 분할 단계는 logN이 되므로 

병합 정렬의 시간 복잡도는 O(NlogN)입니다.

```cpp

MERGE_SORT(A, p, r)
if p < r
  q = (p + r) / 2
  MERGE_SORT(A, p, q)
  MERGE_SORT(A, q + 1, r)
  MERGE(A, p, q, r) // 이미 정렬된 A[p...q]와 A[q+1....r]을 병합해서 하나의 배열로 만듬

```
		- 병합 정렬의 의사 코드

### 계수 정렬

데이터값 자체를 인덱스로 사용하는, 데이터에 의존적인 정렬 방식입니다.

각 값의 빈도 수를 세어 그 정보를 기반으로 정렬을 수행합니다.

다만 데이터에 음수 값이 있으면 배열의 인덱스로 사용할 수 없기에

계수 정렬을 사용할 수 없으며

또한 원소 값의 범위가 넓거나 간격이 넓게 분포되어 있으면

간격까지 메모리에 넣어야해서 비효율적인 정렬이 됩니다.

계수 정렬의 시간 복잡도는 O(N+K))(K는 count 배열) 입니다.


```cpp

//A는 입력 배열이고, k는 입력 배열의 최대값
COUNTING-SORT(A, k)
  count ← 크기가 k + 1인 0으로 채워진 배열
  output ← 입력 배열과 같은 크기의 배열
  for i = 0 to A.length - 1
      count[A[i]] ← count[A[i]] + 1

  idx ← 0
  for i = 0 to k-1
      while (count[i]--) {
          arr[idx++] = i;
      }
```
		- 계수 정렬의 의사 코드


