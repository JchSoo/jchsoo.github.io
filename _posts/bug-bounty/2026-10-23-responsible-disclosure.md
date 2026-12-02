---
layout: post
title: "Fuzzing"
description: "Fuzzer와 Fuzzing이란"
categories: [bug-bounty]
tags: [bug-bounty, security]
---

# Fuzzing의 개념과 종류, 그리고 Fuzzer

## 1. Fuzzing이란?

프로그램의 취약점을 찾는 방법에는 소스코드를 직접 분석하는 방법, 바이너리를 리버싱하는 방법, 프로그램을 실행하면서 동작을 분석하는 방법 등 다양한 방법이 존재한다.

이번에는 이러한 방법 중 하나인 Fuzzing에 대해 알아보고, Fuzzing을 수행하는 여러 Fuzzer의 특징과 차이점을 정리해 보려고 한다.

Fuzzing(퍼징)이란 프로그램에 다양한 입력값을 반복적으로 전달하여 프로그램에서 발생하는 비정상적인 동작이나 버그, 잠재적인 취약점을 발견하는 소프트웨어 테스트 기법이다.

그리고 이러한 Fuzzing을 자동화하여 수행하는 도구를 Fuzzer(퍼저)라고 한다.

프로그램을 개발할 때 개발자가 모든 입력값을 고려하여 테스트하는 것은 현실적으로 어렵다. 특히 파일을 파싱하거나 외부로부터 데이터를 전달받는 프로그램의 경우 입력값의 조합이 매우 많아 사람이 직접 테스트하기에는 한계가 있다.

Fuzzing은 이러한 테스트 과정을 자동화하여 사람이 예상하지 못했던 입력값에 의한 문제를 발견하는 것을 목적으로 한다.

Fuzzing을 통해 발견할 수 있는 대표적인 문제는 다음과 같다.

- Buffer Overflow
- Heap Overflow
- Use After Free
- Double Free
- Integer Overflow
- Out-of-Bounds Read / Write
- 무한 루프 및 비정상적인 자원 사용
- 프로그램의 논리적 오류

단, 모든 버그가 프로그램의 Crash로 이어지는 것은 아니며, 반대로 모든 Crash가 보안 취약점인 것도 아니다. 따라서 Fuzzing을 통해 발견한 문제에 대해 추가적인 분석이 필요하다.

## 2. Fuzzing의 동작 원리

Fuzzing은 기본적으로 입력값을 생성하고, 이를 프로그램에 전달한 뒤 실행 결과를 확인하는 과정을 반복한다.

Coverage-Guided Fuzzing의 경우 이를 조금 더 구체적으로 나타내면 다음과 같다.

1. 초기 입력값(Seed)을 준비한다.
2. 입력값을 선택하고 변형(Mutation)한다.
3. 변형된 입력값을 대상 프로그램에 전달한다.
4. 프로그램을 실행하고 동작 및 Coverage를 확인한다.
5. 새로운 실행 경로를 발견했다면 해당 입력값을 Corpus에 추가한다.
6. Crash 등의 비정상적인 동작이 발생했다면 해당 입력값을 별도로 저장한다.
7. 위의 과정을 반복한다.

이 과정에서 사용되는 몇 가지 개념을 먼저 알아보자.

### 2.1. Seed와 Corpus

Seed는 Fuzzing을 수행할 때 사용되는 초기 입력 데이터이다.

예를 들어 PNG 파일을 처리하는 프로그램에 대해 Fuzzing을 진행한다고 가정하면, 정상적으로 구성된 여러 PNG 파일을 Seed로 사용할 수 있다.

Corpus는 Fuzzing 과정에서 활용되는 입력 데이터의 집합을 의미한다. 초기에는 Seed로 구성되며, Fuzzing이 진행됨에 따라 새로운 실행 경로나 특징을 발견한 입력값들이 추가될 수 있다.

초기 Corpus를 어떻게 구성하느냐에 따라서도 Fuzzing의 효율에 차이가 발생할 수 있다.

### 2.2. Mutation

Mutation은 기존 입력값의 일부를 변형하여 새로운 입력값을 만드는 과정이다.

대표적인 Mutation 방법은 다음과 같다.

- 특정 Bit를 반전시키는 Bit Flip
- 특정 Byte를 다른 값으로 변경
- 데이터의 일부를 삽입하거나 삭제
- 정수 값을 경계값으로 변경
- 서로 다른 입력 데이터의 일부를 결합

정상적인 입력값을 기반으로 변형을 진행하면 완전히 무작위로 데이터를 생성하는 것보다 입력 형식을 유지하면서 다양한 테스트를 수행하기 유리할 수 있다.

### 2.3. Code Coverage

Code Coverage는 프로그램을 실행했을 때 전체 코드 중 어떠한 부분이 실행되었는지를 나타내는 지표이다.

예를 들어 프로그램 내부에 여러 조건문이 존재한다고 가정해 보자.

입력값을 아무리 많이 생성하더라도 모든 입력값이 동일한 조건문에서 거부된다면, 그 이후에 존재하는 코드에 대해서는 테스트가 이루어지지 않는다.

따라서 단순히 많은 입력값을 생성하는 것뿐만 아니라 기존에 실행되지 않았던 코드에 도달할 수 있는 입력값을 생성하는 것도 중요하다.

Coverage를 측정하는 방법에는 다음과 같은 것들이 존재한다.

| 종류 | 설명 |
|---|---|
| Function Coverage | 어떤 함수가 실행되었는지 측정 |
| Basic Block Coverage | 어떤 Basic Block이 실행되었는지 측정 |
| Edge Coverage | Basic Block 사이의 어떤 전이가 실행되었는지 측정 |
| Branch Coverage | 조건 분기의 각 방향이 실행되었는지 측정 |
| Path Coverage | 어떤 실행 경로가 실행되었는지 측정 |

전체 실행 경로를 구분하는 Path Coverage는 반복문이나 복잡한 분기 구조로 인해 관리하기 어려울 수 있다. 이러한 이유로 많은 Coverage-Guided Fuzzer에서는 Edge Coverage나 Basic Block Coverage 등을 활용한다.

### 2.4. Instrumentation

그렇다면 Fuzzer는 프로그램의 어떤 부분이 실행되었는지를 어떻게 알 수 있을까?

이를 위해 Instrumentation이라는 기법을 사용할 수 있다.

Instrumentation은 프로그램의 실행 정보를 수집하기 위한 코드를 삽입하거나 실행 환경을 계측하는 과정이다.

소스코드를 확보할 수 있다면 컴파일 과정에서 Coverage를 수집하기 위한 코드를 삽입할 수 있다.

반대로 소스코드 없이 바이너리만 존재하는 경우에는 Dynamic Binary Instrumentation(DBI) 등의 방법을 이용해 실행 중인 바이너리의 정보를 수집할 수 있다.

Instrumentation을 통해 수집한 정보를 Fuzzer가 전달받으면 어떤 입력값이 새로운 코드 영역을 실행시켰는지 판단할 수 있게 된다.

### 2.5. Fuzz Harness

Fuzz Harness란 Fuzzer와 테스트 대상 프로그램 또는 함수 사이를 연결해 주는 코드이다.

프로그램 전체를 실행하는 대신 특정 파일을 파싱하는 함수나 특정 데이터를 처리하는 함수만 반복적으로 호출하도록 구성할 수 있다.

프로그램을 실행할 때마다 불필요한 초기화 과정이나 다른 기능들이 실행된다면 그만큼 Fuzzing에 소요되는 시간도 증가한다.

따라서 분석하고자 하는 기능에 집중하여 Fuzz Harness를 작성하면 Fuzzing의 효율을 높일 수 있다.

### 2.6. Sanitizer

프로그램에서 메모리 오류가 발생한다고 해서 항상 Crash가 발생하는 것은 아니다.

할당된 메모리 범위를 벗어나 데이터를 읽거나 쓰더라도 상황에 따라 프로그램이 정상적으로 실행되는 것처럼 보일 수 있다.

이러한 오류를 발견하기 위해 Sanitizer를 함께 사용할 수 있다.

| Sanitizer | 설명 |
|---|---|
| ASan(AddressSanitizer) | 메모리 범위 초과 접근, Use After Free 등의 탐지 |
| UBSan(UndefinedBehaviorSanitizer) | 정의되지 않은 동작 중 지원되는 유형의 탐지 |
| MSan(MemorySanitizer) | 초기화되지 않은 메모리의 사용 탐지 |
| LSan(LeakSanitizer) | 메모리 누수 탐지 |

Fuzzer가 다양한 입력값을 생성하고 실행하는 역할을 한다면 Sanitizer는 해당 실행 과정에서 발생하는 특정 유형의 오류를 탐지하는 역할을 한다고 볼 수 있다.

## 3. Fuzzing의 종류

Fuzzing을 분류하는 기준은 하나만 존재하는 것이 아니다.

프로그램의 내부 정보를 얼마나 활용하는지에 따라 분류할 수도 있고, 입력값을 어떤 방식으로 생성하는지에 따라 분류할 수도 있다.

### 3.1. 프로그램의 내부 정보 활용에 따른 분류

#### Black-box Fuzzing

Black-box Fuzzing은 프로그램 내부의 실행 정보를 활용하지 않고 입력값과 그에 따른 외부 동작을 중심으로 테스트하는 방식이다.

프로그램에 다양한 입력값을 전달하고 Crash, 응답값, Timeout 등의 결과를 확인한다.

프로그램의 내부 구조를 분석하거나 Instrumentation을 수행하지 않아도 된다는 장점이 존재한다.

반면 어떠한 코드가 실행되었는지 알기 어렵기 때문에 이미 테스트했던 코드에 대해서만 반복적으로 테스트할 가능성이 존재한다.

#### White-box Fuzzing

White-box Fuzzing은 프로그램 내부의 코드 및 실행 조건을 분석하여 입력값을 생성하는 방식이다.

대표적으로 Symbolic Execution이나 Constraint Solving 등의 기법을 활용할 수 있다.

프로그램의 분기 조건을 분석하여 특정 코드 영역에 도달할 수 있는 입력값을 계산할 수 있다는 장점이 존재한다.

하지만 프로그램의 구조가 복잡해질수록 분석해야 하는 실행 경로와 조건식이 증가하여 많은 연산 비용이 발생할 수 있다.

대표적인 문제로 Path Explosion 문제가 존재한다.

#### Grey-box Fuzzing

Grey-box Fuzzing은 Black-box와 White-box의 중간에 해당하는 방식이다.

프로그램 전체의 의미나 모든 분기 조건을 분석하지는 않지만, Coverage와 같은 일부 내부 실행 정보를 활용하여 Fuzzing을 수행한다.

새로운 코드 영역에 도달한 입력값을 보존하고 이를 기반으로 새로운 입력값을 생성함으로써 단순히 무작위 입력값만 생성하는 것보다 효율적인 탐색이 가능하다.

대표적인 Fuzzer로 AFL, AFL++, libFuzzer, Jackalope 등이 존재한다.

| 구분 | Black-box | Grey-box | White-box |
|---|---|---|---|
| 내부 정보 활용 | 거의 없음 | 일부 활용 | 상세 분석 |
| Coverage 활용 | 일반적으로 X | 주로 O | 활용 가능 |
| 입력값 생성 | 무작위 생성 및 변형 등 | 실행 피드백 기반 | 실행 조건 분석 등 |
| 분석 비용 | 비교적 낮음 | 중간 | 비교적 높음 |
| 대표적인 한계 | 깊은 코드 영역 탐색 | 복잡한 분기 조건 | Path Explosion |

여기서 주의할 점은 소스코드의 존재 여부만으로 Black-box와 Grey-box를 구분하는 것은 아니라는 점이다.

소스코드 없이 바이너리만 존재하더라도 Instrumentation을 통해 Coverage를 수집하여 활용한다면 Grey-box Fuzzing으로 분류할 수 있다.

### 3.2. 입력값 생성 방식에 따른 분류

#### Random Fuzzing

무작위로 입력값을 생성하여 프로그램에 전달하는 방식이다.

구현이 간단하고 사전 정보가 없어도 수행할 수 있지만, 입력 형식이 복잡한 프로그램에서는 대부분의 입력값이 검증 과정에서 거부될 수 있다.

#### Mutation-based Fuzzing

기존에 존재하는 입력값을 변형하여 새로운 입력값을 생성하는 방식이다.

정상적인 파일이나 데이터를 기반으로 테스트할 수 있기 때문에 프로그램 내부의 더 깊은 영역까지 도달할 가능성을 높일 수 있다.

다만 초기 Corpus의 품질에 영향을 받을 수 있으며 입력 형식이 복잡한 경우 단순한 Mutation으로는 유효한 데이터를 생성하기 어려울 수 있다.

AFL++와 libFuzzer 등이 대표적으로 이러한 방식을 사용한다.

#### Generation-based Fuzzing

기존 입력값을 변형하는 대신 입력 데이터의 형식이나 규칙을 정의하고 이를 바탕으로 새로운 데이터를 생성하는 방식이다.

예를 들어 JSON, XML, JavaScript 등의 문법을 정의한 뒤 해당 문법을 기반으로 입력값을 생성할 수 있다.

이를 통해 입력 형식이 복잡한 프로그램의 내부 로직을 테스트하는 데 유리할 수 있다.

하지만 입력 데이터의 구조나 문법을 사전에 파악하고 정의해야 한다는 단점이 존재한다.

#### Structure-aware Fuzzing

입력 데이터의 내부 구조를 고려하여 Fuzzing을 진행하는 방식이다.

단순히 Byte 단위로 입력값을 변형하는 것이 아니라 필드, 자료구조, 문법 등의 단위로 입력값을 변형하거나 생성한다.

복잡한 파일 포맷이나 프로토콜을 대상으로 Fuzzing을 진행할 때 활용할 수 있으며, Mutation-based Fuzzing과 Generation-based Fuzzing 모두에 적용될 수 있다.

### 3.3. 그 외의 Fuzzing 방식

#### Coverage-Guided Fuzzing

프로그램의 Coverage를 피드백으로 활용하여 입력값 생성 방향을 결정하는 방식이다.

새로운 실행 영역을 발견한 입력값을 Corpus에 추가하고, 이를 기반으로 다시 Mutation을 진행한다.

#### Directed Fuzzing

프로그램 전체의 Coverage를 높이는 것보다 특정 함수나 코드 위치에 도달하는 것을 목표로 하는 방식이다.

특정 코드 영역에 대한 테스트나 패치 검증 등에 활용할 수 있다.

대표적으로 AFLGo가 존재한다.

#### Hybrid Fuzzing

일반적인 Fuzzing과 Symbolic Execution 등의 분석 기법을 결합한 방식이다.

Fuzzer를 이용하여 빠르게 다양한 실행 영역을 탐색하고, 단순한 Mutation만으로는 탐색하기 어려운 실행 조건에 대해서는 별도의 분석 기법을 활용한다.

각 기법의 장점을 결합할 수 있지만 여러 분석 과정이 추가되므로 구현 및 실행 비용이 증가할 수 있다.

이러한 분류들은 서로 배타적인 것이 아니다.

예를 들어 AFL++는 Grey-box Fuzzer이면서 Mutation-based Fuzzer이고, Coverage-Guided Fuzzer이기도 하다.

## 4. Fuzzer의 종류

### 4.1. AFL / AFL++

https://github.com/AFLplusplus/AFLplusplus

AFL(American Fuzzy Lop)은 Coverage-Guided Fuzzing의 대표적인 Fuzzer이다.

AFL++는 기존 AFL을 기반으로 다양한 Fuzzing 기법과 최적화 기능을 추가한 프로젝트이다.

AFL++는 입력값을 변형하고 프로그램을 실행한 뒤 새로운 Coverage가 발견되었는지를 확인하는 방식으로 동작한다.

새로운 실행 정보를 발견한 입력값은 이후 Fuzzing에 활용되며, Crash나 Hang을 발생시킨 입력값은 별도로 저장된다.

#### Instrumentation

소스코드가 존재하는 경우 AFL++에서 제공하는 컴파일러 래퍼를 이용하여 컴파일 과정에서 Instrumentation을 수행할 수 있다.

대표적으로 afl-clang-fast, afl-clang-lto 등이 존재한다.

소스코드가 없는 경우에도 QEMU Mode, FRIDA Mode 등을 활용하여 바이너리를 대상으로 Coverage-Guided Fuzzing을 수행할 수 있다.

#### Fork Server

일반적으로 프로그램을 실행하기 위해서는 프로세스를 생성하고 프로그램을 메모리에 로드하는 등의 과정이 필요하다.

Fuzzing에서는 이러한 실행 과정이 매우 많이 반복되므로 프로그램 초기화에 사용되는 시간 역시 전체 Fuzzing 성능에 영향을 미치게 된다.

AFL 계열의 Fork Server는 초기화된 프로세스를 기반으로 fork()를 수행하여 자식 프로세스에서 테스트를 진행하는 방식이다.

매번 프로그램을 처음부터 실행하는 것보다 반복되는 초기화 비용을 줄일 수 있으며, 각 테스트를 별도의 자식 프로세스에서 수행할 수 있다.

#### Persistent Mode

Persistent Mode는 하나의 프로세스에서 여러 입력값에 대한 테스트를 반복적으로 수행하는 방식이다.

매번 새로운 프로세스를 생성할 필요가 없으므로 Fork Server 방식보다도 프로세스 생성에 따른 비용을 줄일 수 있다.

다만 이전 실행에서 변경된 전역 변수나 메모리 상태 등이 다음 실행에 영향을 주지 않도록 주의해야 한다.

#### AFL++의 특징

- Coverage를 기반으로 한 입력값 선택
- 다양한 Mutation 및 입력값 스케줄링 전략
- Compile-time Instrumentation 지원
- QEMU, FRIDA를 이용한 Binary-only Fuzzing 지원
- Fork Server와 Persistent Mode를 통한 실행 속도 개선
- Custom Mutator 및 병렬 Fuzzing 지원

AFL++는 소스코드가 존재하는 프로그램부터 바이너리만 존재하는 프로그램까지 다양한 대상을 테스트할 수 있다는 점에서 범용성이 높은 Fuzzer라고 볼 수 있다.

### 4.2. Jackalope

https://github.com/googleprojectzero/Jackalope

Jackalope는 Google Project Zero에서 공개한 Coverage-Guided Fuzzer이다.

Windows, macOS, Linux, Android 환경에서 바이너리를 대상으로 Fuzzing을 수행할 수 있다는 특징이 존재한다.

#### TinyInst

Jackalope는 기본적으로 TinyInst라는 Dynamic Binary Instrumentation 도구를 사용한다.

https://github.com/googleprojectzero/TinyInst

TinyInst는 프로그램의 실행 과정에서 바이너리를 계측하여 실행 정보를 수집할 수 있도록 한다.

이를 통해 소스코드가 없는 프로그램에서도 Coverage를 수집할 수 있으며, 사용자가 계측하고자 하는 모듈을 지정할 수도 있다.

Jackalope는 이렇게 수집된 Coverage를 기반으로 새로운 입력값의 유효성을 판단한다.

또한 Linux에서는 소스코드가 존재하는 경우 SanitizerCoverage를 사용하는 방식도 지원한다.

#### Jackalope의 구조

Jackalope는 여러 구성 요소로 나뉘어 있으며, 사용자가 각 구성 요소의 동작을 변경할 수 있도록 설계되어 있다.

| 구성 요소 | 역할 |
|---|---|
| Fuzzer | 전체 Fuzzing 과정 및 Corpus 관리 |
| Sample | 입력 데이터 관리 |
| Mutator | 입력 데이터 변형 |
| Instrumentation | 대상 프로그램 실행 및 Coverage 수집 |
| SampleDelivery | 대상 프로그램에 입력값 전달 |
| Server / Client | 분산 Fuzzing 및 결과 공유 |

Fuzzing 대상에 적합하도록 Mutation 방식을 직접 구현하거나 Instrumentation 및 입력 데이터 전달 방식을 변경할 수 있다는 특징이 있다.

입력값을 파일로 전달하는 방식뿐만 아니라 Shared Memory를 이용하여 전달하는 방식도 지원한다.

Shared Memory를 사용하도록 대상 프로그램을 구성하면 반복적인 파일 입출력 비용을 줄일 수 있다.

#### Jackalope의 특징

- TinyInst 기반 Dynamic Binary Instrumentation
- Windows, macOS, Linux, Android 지원
- Binary-only Fuzzing 지원
- 특정 모듈 및 함수를 중심으로 테스트 가능
- 파일 및 Shared Memory 기반 입력값 전달
- Custom Mutator 및 Grammar-based Mutation 지원
- 여러 시스템을 이용한 분산 Fuzzing 지원

AFL++와 Jackalope 모두 바이너리를 대상으로 Coverage-Guided Fuzzing을 수행할 수 있다.

다만 AFL++가 다양한 Instrumentation 방식과 Mutation 전략을 제공하는 범용적인 Fuzzer라면, Jackalope는 여러 운영체제의 바이너리 분석과 Fuzzer 구성 요소의 커스터마이징에 강점을 가지고 있다고 볼 수 있다.

### 4.3. libFuzzer

https://llvm.org/docs/LibFuzzer.html

libFuzzer는 LLVM에서 제공하는 In-process Coverage-Guided Fuzzing 엔진이다.

AFL++의 일반적인 Fork Server 방식과 달리 테스트할 함수와 Fuzzer를 하나의 프로그램으로 구성하여 동일한 프로세스에서 테스트를 반복하는 방식이다.

libFuzzer에서는 일반적으로 LLVMFuzzerTestOneInput이라는 함수를 구현한다.

이 함수는 입력 데이터의 주소와 크기를 전달받으며, 해당 데이터를 테스트하고자 하는 함수에 전달하는 Fuzz Harness의 역할을 수행한다.

libFuzzer는 LLVM의 SanitizerCoverage를 이용해 실행 정보를 수집한다.

특히 ASan, UBSan 등의 Sanitizer와 함께 사용하기 편리하며 라이브러리 내부의 특정 함수나 파일 파싱 기능 등을 테스트하는 데 적합하다.

#### libFuzzer의 특징

- In-process Fuzzing
- LLVM SanitizerCoverage 기반 Coverage 수집
- 일반적으로 소스코드 및 재컴파일 필요
- 특정 함수나 라이브러리를 대상으로 테스트하기 용이
- Sanitizer와의 연동
- Custom Mutator 지원

다만 하나의 프로세스에서 테스트를 반복하므로 전역 변수나 이전 실행에서 변경된 상태를 적절하게 관리해야 한다.

또한 공식 문서에 따르면 기존 개발진은 Centipede라는 다른 Fuzzing 엔진 개발로 이동하였으며, libFuzzer는 주요 버그 수정 중심으로 유지되고 있다.

### 4.4. syzkaller

https://github.com/google/syzkaller

앞에서 살펴본 Fuzzer들이 주로 일반적인 프로그램이나 라이브러리를 대상으로 사용된다면, syzkaller는 운영체제의 Kernel을 대상으로 Fuzzing을 수행하는 Fuzzer이다.

Kernel은 사용자 프로그램으로부터 System Call을 통해 다양한 요청을 전달받는다.

syzkaller는 System Call의 인자와 호출 순서 등을 생성하고 변형하여 Kernel에서 발생하는 비정상적인 동작을 탐지한다.

단순히 하나의 System Call만 테스트하는 것이 아니라 여러 System Call을 조합하여 Kernel 내부의 상태 변화를 테스트할 수 있다는 특징이 존재한다.

Linux 환경에서는 KCOV를 이용하여 Kernel의 Coverage를 수집하고, KASAN 등의 탐지 도구를 함께 사용할 수 있다.

Kernel에서 발생하는 오류는 운영체제 전체의 동작에 영향을 줄 수 있으므로 가상 머신 등을 이용해 테스트 환경을 분리하는 것이 일반적이다.

#### syzkaller의 특징

- Kernel Fuzzing에 특화
- System Call 및 호출 순서 기반 입력값 생성
- Coverage-Guided Fuzzing
- 가상 머신 기반 테스트 환경 구성
- Kernel Crash 및 재현 데이터 수집
- Linux 및 여러 운영체제 Kernel 지원

## 5. Fuzzer별 차이점

앞에서 알아본 Fuzzer들을 비교하면 다음과 같다.

| 구분 | AFL++ | Jackalope | libFuzzer | syzkaller |
|---|---|---|---|---|
| 주요 대상 | 일반 프로그램, 바이너리 | 바이너리 | 함수, 라이브러리 | 운영체제 Kernel |
| Coverage-Guided | O | O | O | O |
| 소스코드 없이 사용 | 가능 | 가능 | 일반적으로 어려움 | 대상 환경에 따라 다름 |
| 대표 계측 방식 | Compiler, QEMU, FRIDA | TinyInst | SanitizerCoverage | KCOV 등 |
| 주요 실행 방식 | Fork Server, Persistent | 프로세스 및 함수 반복 실행 | In-process | VM 및 Kernel 실행 |
| 입력 데이터 | 파일, Byte 데이터 등 | 파일, Shared Memory 등 | Byte 배열 | System Call 조합 |
| 주요 특징 | 범용성 및 다양한 최적화 | 바이너리 계측 및 확장성 | 함수 단위 테스트 | Kernel 특화 |

각각의 Fuzzer가 서로 완전히 다른 Fuzzing 방식을 사용한다고 생각할 수 있지만, 위에서 알아본 Fuzzer들은 모두 Coverage를 활용한다는 공통점이 존재한다.

차이가 발생하는 부분은 주로 테스트 대상, Instrumentation 방식, 입력값을 전달하는 방식, 프로그램을 반복적으로 실행하는 방식 등이다.

따라서 단순히 어떤 Fuzzer의 성능이 더 좋은지를 판단하기보다는 대상 프로그램의 특성에 따라 적절한 Fuzzer를 선택하는 것이 중요하다.

예를 들어 소스코드가 존재하는 라이브러리를 대상으로 한다면 libFuzzer를 고려할 수 있고, macOS의 바이너리만 존재하는 프로그램을 대상으로 한다면 Jackalope를 고려할 수 있다.

## 6. Google Fuzzing과 관련 프로젝트

https://github.com/google/fuzzing

미션에서 제공된 Google Fuzzing Repository는 하나의 Fuzzer를 구현한 프로젝트라기보다는 Fuzzing과 관련된 학습 자료, 예제, 연구 내용 등을 정리한 Repository이다.

Fuzzing의 기본 개념뿐만 아니라 Fuzz Target의 작성 방법, Structure-aware Fuzzing 등의 내용을 다루고 있다.

해당 Repository에서는 여러 Fuzzing 관련 프로젝트도 소개하고 있다.

### OSS-Fuzz

https://github.com/google/oss-fuzz

OSS-Fuzz는 오픈소스 소프트웨어에 대해 지속적인 Fuzzing을 수행하기 위한 서비스이다.

AFL++, libFuzzer 등의 Fuzzing 엔진과 Sanitizer를 활용하여 오픈소스 프로젝트에서 발생하는 버그 및 잠재적인 취약점을 발견하는 것을 목적으로 한다.

### ClusterFuzz

https://github.com/google/clusterfuzz

대규모 Fuzzing을 수행하기 위한 자동화 인프라이다.

여러 시스템에서 Fuzzing을 수행하고 발견된 Crash의 수집, 중복 제거, 재현 등의 과정을 자동화할 수 있다.

### FuzzBench

https://github.com/google/fuzzbench

여러 Fuzzer의 성능을 비교하고 평가하기 위한 프로젝트이다.

동일한 테스트 대상과 통제된 실험 환경을 기반으로 여러 Fuzzer의 Coverage 등을 비교할 수 있도록 한다.

즉, AFL++나 libFuzzer가 실제 Fuzzing을 수행하는 엔진이라면 OSS-Fuzz와 ClusterFuzz는 Fuzzing을 지속적으로 수행하고 관리하기 위한 서비스 및 인프라이고, FuzzBench는 Fuzzer를 평가하기 위한 도구라고 볼 수 있다.

## 7. Fuzzing의 성능 평가

Fuzzer를 비교할 때 단순히 얼마나 많은 입력값을 테스트했는지만으로 성능을 판단하기는 어렵다.

대표적으로 다음과 같은 지표들을 고려할 수 있다.

| 평가 지표 | 설명 |
|---|---|
| Executions per Second | 초당 테스트를 수행한 횟수 |
| Code Coverage | 테스트 과정에서 실행한 코드 영역 |
| Unique Crashes | 중복 제거 기준으로 구분된 Crash의 수 |
| Time to First Crash | 최초 Crash를 발견하기까지 걸린 시간 |
| Corpus Size | Fuzzing 과정에서 관리하는 입력 데이터의 규모 |
| Resource Usage | CPU, 메모리 등의 자원 사용량 |

초당 실행 횟수가 많더라도 동일한 코드 영역만 반복적으로 실행한다면 효율적인 Fuzzing이라고 보기 어려울 수 있다.

반대로 Coverage가 높다고 해서 반드시 많은 취약점을 발견할 수 있는 것도 아니다.

또한 서로 다른 Crash가 실제로는 동일한 원인에 의해 발생할 수 있기 때문에 Unique Crash의 수와 실제 발견한 버그의 수 역시 구분해야 한다.

Fuzzer의 성능을 비교하기 위해서는 동일한 대상 프로그램, 초기 Corpus, 실행 시간, CPU 및 메모리 환경 등을 설정하고 여러 차례 반복하여 실험할 필요가 있다.

## 8. Fuzzing의 한계

Fuzzing은 취약점 탐색 과정을 자동화할 수 있다는 장점이 존재하지만 몇 가지 한계 또한 존재한다.

첫 번째로, 복잡한 조건문이나 입력값 검증 과정으로 인해 특정 코드 영역까지 도달하기 어려울 수 있다.

특히 체크섬, 해시값 검증, 복잡한 데이터 구조 등을 사용하는 프로그램에서는 단순한 Mutation만으로 유효한 입력값을 만들기 어려울 수 있다.

두 번째로, 높은 Coverage가 프로그램의 안전성을 보장하는 것은 아니다.

특정 코드가 실행되었다고 하더라도 모든 입력값이나 프로그램 상태에 대한 테스트가 이루어진 것은 아니기 때문이다.

세 번째로, 비정상적인 동작에 대한 판단 기준이 필요하다.

메모리 관련 오류는 Crash나 Sanitizer를 통해 발견할 수 있지만 프로그램의 논리적 오류는 정상적인 동작과 비정상적인 동작을 구분하는 별도의 검증 과정이 필요할 수 있다.

마지막으로, Fuzzing을 통해 Crash를 발견한 이후에도 실제 오류가 발생한 원인과 보안에 미치는 영향 등을 분석하는 과정이 필요하다.

결국 Fuzzing은 취약점 분석의 모든 과정을 자동화하는 도구라기보다는 분석할 가치가 있는 입력값과 프로그램의 비정상적인 동작을 자동으로 탐색하는 기법이라고 볼 수 있다.

## 9. 마무리

이번에 Fuzzing에 대해 정리하면서 중요하게 살펴본 부분은 단순히 무작위 입력값을 얼마나 많이 생성하느냐가 아니라, 어떠한 방식으로 새로운 실행 경로에 도달할 수 있는 입력값을 생성하느냐였다.

특히 Coverage-Guided Fuzzing에서는 프로그램의 실행 정보를 다시 입력값 생성 과정에 활용한다는 점이 흥미로웠다.

기존에 공부했던 리버싱이나 바이너리 분석과 연관 지어 생각해 보면, 소스코드가 존재하지 않는 상황에서도 Dynamic Binary Instrumentation을 활용해 프로그램의 실행 정보를 수집하고 이를 다시 Fuzzing 과정에 활용할 수 있다는 점에서 Jackalope와 같은 Binary Fuzzer를 직접 사용해 보고 싶다.

또한 Fuzzer 자체의 성능뿐만 아니라 초기 Corpus의 구성, Fuzz Harness의 구현, Instrumentation 방식 등에 따라서도 결과에 큰 차이가 발생할 수 있다는 것을 알 수 있었다.

이후에는 동일한 테스트 프로그램을 대상으로 AFL++와 Jackalope 등을 직접 실행해 보고, 같은 시간 동안 발견한 Coverage, Crash의 수, 초당 실행 횟수 등에 어떤 차이가 발생하는지 비교해 보고자 한다.

나아가 CFF(Control Flow Flattening)나 BCF(Bogus Control Flow) 등의 난독화 기법이 적용된 바이너리를 대상으로 Fuzzing을 진행했을 때, 변경된 Control Flow가 Coverage-Guided Fuzzing의 효율에 어떠한 영향을 미치는지도 살펴보면 흥미로울 것 같다.
