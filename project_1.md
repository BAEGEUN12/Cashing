# SimpleScalar를 활용한 캐시 메모리 성능 분석

**Computer Architecture · Fall 2026 Term Project**  
**팀 구성:** 1인 1조  
**학번:** 22212027  
**이름:** 배 근 웅  
**실험 환경:** VMware Workstation / Ubuntu 22.04 / SimpleScalar 3.0
(Alpha target)  


------------------------------------------------------------------------

## 목차

- [보고서 요약](#summary)
- [1. SimpleScalar 사용법 및 소스코드에 대한 세미나 결과서](#section-1)
  - [1.1 SimpleScalar 개요](#section-1-1)
  - [1.2 SimpleScalar 주요 시뮬레이터](#section-1-2)
  - [1.3 Sim-Cache 실행 형식](#section-1-3)
  - [1.4 주요 캐시 성능 지표](#section-1-4)
  - [1.5 SimpleScalar 소스코드 구조 분석](#section-1-5)
    - [1.5.1 시뮬레이터 옵션 설정: `sim-cache.c`](#section-1-5-1)
    - [1.5.2 캐시 생성 및 동작: `cache.c`](#section-1-5-2)
    - [1.5.3 소스코드 확인 명령](#section-1-5-3)
- [2. SimpleScalar 설치 및 실행 과정에 대한 설명](#section-2)
  - [2.1 실습 환경](#section-2-1)
  - [2.2 필수 패키지 설치](#section-2-2)
  - [2.3 설치 디렉터리 및 압축 파일 준비](#section-2-3)
  - [2.4 환경 변수 설정](#section-2-4)
  - [2.5 simpleutils 설치](#section-2-5)
  - [2.6 simplesim 설치 및 실행 검증](#section-2-6)
  - [2.7 Benchmark 설치](#section-2-7)
  - [2.8 실험 결과 저장 구조](#section-2-8)
- [3. SimpleScalar 실습 결과 제시 및 결과 분석](#section-3)
  - [3.1 실험 목적](#section-3-1)
  - [3.2 실험에 사용한 벤치마크](#section-3-2)
  - [3.3 실험 통제 조건](#section-3-3)
  - [3.4 L1 Data Cache 실험 구성](#section-3-4)
  - [3.5 기존 캐시 구성 실험 결과](#section-3-5)
    - [3.5.1 Gzip 결과](#section-3-5-1)
    - [3.5.2 MCF 결과](#section-3-5-2)
  - [3.6 실험 1: 캐시 용량 변화](#section-3-6)
  - [3.7 실험 2: 캐시 블록 크기 변화](#section-3-7)
    - [3.7.1 L2D 지역 미스율과의 관계](#section-3-7-1)
    - [3.7.2 Writeback 횟수와 데이터 전송량](#section-3-7-2)
  - [3.8 실험 3: 캐시 연관도 변화](#section-3-8)
  - [3.9 실험 4: 캐시 교체 정책 변화](#section-3-9)
  - [3.10 종합 분석](#section-3-10)
    - [3.10.1 변수별 영향 비교](#section-3-10-1)
    - [3.10.2 가장 낮은 미스율을 기록한 구성](#section-3-10-2)
    - [3.10.3 두 벤치마크의 차이](#section-3-10-3)
  - [3.11 실험의 한계 및 추가 연구 방향](#section-3-11)
- [4. 캐시의 동작 알고리즘 자체를 변경하기 위한 SimpleScalar 소스코드 수정](#section-4)
  - [4.1 실험 목적](#section-4-1)
  - [4.2 MRU 교체 알고리즘 설계](#section-4-2)
  - [4.3 SimpleScalar 소스코드 수정 과정](#section-4-3)
    - [4.3.1 소스코드 위치 확인 및 편집 준비](#section-4-3-1)
    - [4.3.2 Step 1 --- 새로운 교체 정책 선언 (`cache.h`, 106행)](#section-4-3-2)
    - [4.3.3 Step 2 --- 명령행 옵션 등록 (`cache.c`, 412행)](#section-4-3-3)
    - [4.3.4 Step 3 --- 정책 이름 출력 등록 (`cache.c`, 431행)](#section-4-3-4)
    - [4.3.5 Step 4 --- Cache Miss 발생 시 MRU 교체 알고리즘 구현 (`cache.c`, 586행)](#section-4-3-5)
    - [4.3.6 Step 5 --- Cache Hit 발생 시 최근 사용 순서 갱신 (`cache.c`, 691행)](#section-4-3-6)
    - [4.3.7 수정된 알고리즘의 동작 흐름](#section-4-3-7)
    - [4.3.8 수정된 소스코드 재컴파일](#section-4-3-8)
    - [4.3.9 수정 위치 및 적용 여부 확인](#section-4-3-9)
  - [4.4 실험 환경 및 조건](#section-4-4)
    - [4.4.1 실험 재현 명령어](#section-4-4-1)
    - [4.4.2 결과 추출 및 확인](#section-4-4-2)
  - [4.5 실험 결과](#section-4-5)
    - [4.5.1 MRU 실측 통계](#section-4-5-1)
    - [4.5.2 기존 교체 정책과의 비교](#section-4-5-2)
    - [4.5.3 LRU 대비 MRU의 변화량](#section-4-5-3)
  - [4.6 결과 분석 및 고찰](#section-4-6)
    - [4.6.1 시간적 지역성과 교체 정책의 관계](#section-4-6-1)
    - [4.6.2 벤치마크에 따른 영향 차이](#section-4-6-2)
    - [4.6.3 Writeback 증가와 하위 계층의 접근 부담](#section-4-6-3)
    - [4.6.4 L2D 지역 미스율의 해석](#section-4-6-4)
  - [4.7 결론 및 한계](#section-4-7)
- [5. 종합 결론](#section-5)
- [부록 A. 실험 재현 명령어](#appendix-a)
  - [A.1 공통 실행 함수 및 환경 설정](#section-a-1)
  - [A.2 Gzip 실험](#section-a-2)
  - [A.3 MCF 실험](#section-a-3)
  - [A.4 결과 확인 명령](#section-a-4)
- [참고자료](#references)

------------------------------------------------------------------------

<a name="summary"></a>

## 보고서 요약

본 프로젝트에서는 SimpleScalar 3.0의 `sim-cache`를 이용하여 L1 데이터
캐시(L1D)의 용량, 블록 크기, 연관도, 교체 정책이 캐시 미스에 미치는
영향을 분석하였다. 벤치마크는 정수형 프로그램인 **gzip**과 **mcf**를
사용하였으며, 각 실험에서 1억 개 명령어를 실행하였다. 기존 캐시 구성 비교
실험 18회(9개 구성 × 2개 벤치마크)에 소스코드를 직접 수정한 MRU 추가 실험
2회(1개 구성 × 2개 벤치마크)를 더하여 총 **20회**의 주요 비교 실험을
수행하였다(예비 실행 제외).

주요 관찰 결과는 다음과 같다.

- 블록 크기를 16 B에서 64 B로 변경했을 때 L1D 미스율은 gzip에서
  **67.0%**, mcf에서 **74.8%** 감소하였다.
- 캐시 용량을 8 KiB에서 32 KiB로 증가시켰을 때 gzip의 L1D 미스율은
  9.56%에서 9.20%로 감소했지만, mcf에서는 8.16%에서 8.14%로 거의 변하지
  않았다.
- 연관도와 교체 정책의 변화는 두 벤치마크에서 상대적으로 작은 차이를
  보였다.
- 직접 구현한 MRU 정책의 L1D 미스율은 gzip 9.99%, mcf 8.42%로, 기존
  LRU 대비 미스 횟수가 각각 6.09%, 3.30% 증가하였다.
- 64 B 블록 구성은 실험한 후보 중 가장 낮은 L1D 미스율을 보였으나, 이때
  L2D 지역 미스율은 증가했다. 따라서 L1D 미스율만으로 전체 메모리 계층의
  성능이 개선되었다고 단정할 수 없다.

> **해석 범위:** `sim-cache`는 기능적 캐시 시뮬레이터로, 캐시 접근
> 통계를 제공하지만 실제 프로세서의 실행 시간, CPI, 사이클 단위 미스
> 페널티를 측정하지 않는다. 따라서 본 보고서의 성능 비교는 주로 미스율,
> MPKI, 교체 및 writeback 통계에 근거한다.

------------------------------------------------------------------------

<a name="section-1"></a>

## 1. SimpleScalar 사용법 및 소스코드에 대한 세미나 결과서

<a name="section-1-1"></a>

### 1.1 SimpleScalar 개요

SimpleScalar는 프로그램의 실행 특성과 마이크로아키텍처 구성 요소를
소프트웨어로 모델링하여 컴퓨터 구조를 분석하는 시뮬레이션 도구 모음이다.
명령어 집합 구조(ISA)와 캐시, 분기 예측기, 파이프라인 등의 모델을
설정하고, 실행 결과를 통계로 확인할 수 있다.

본 과제의 목적은 프로그램을 실행하면서 캐시 구성을 바꾸고, 각 구성에서
발생하는 hit, miss, replacement, writeback 통계를 비교하는 것이다. 이를
위해 두 단계 명령어·데이터 캐시를 설정할 수 있는 `sim-cache`를
사용하였다.

<a name="section-1-2"></a>

### 1.2 SimpleScalar 주요 시뮬레이터

| 시뮬레이터     | 주요 기능                    | 특징                                                        |
|:---------------|:-----------------------------|:------------------------------------------------------------|
| `sim-fast`     | 기능적 실행                  | 실행 속도가 빠르지만 상세 오류 검사 및 타이밍 정보는 제한적 |
| `sim-safe`     | 안전 검사 중심의 기능적 실행 | 명령어 실행 중 오류 및 접근 검사를 수행                     |
| `sim-profile`  | 프로그램 특성 통계 수집      | 명령어·주소별 실행 통계를 분석                              |
| `sim-cache`    | 캐시 및 TLB 통계 수집        | L1/L2 명령어·데이터 캐시의 hit/miss 분석                    |
| `sim-bpred`    | 분기 예측 분석               | 분기 예측기의 동작과 정확도 분석                            |
| `sim-outorder` | 비순차 실행 모델링           | 분기 예측, 자원, 실행 파이프라인 등 상세 성능 모델링        |

본 실험에서 사용한 `sim-cache`는 캐시 통계를 수집하는 기능적
시뮬레이터이다. 출력되는 `sim_elapsed_time`은 시뮬레이터 프로그램이
호스트에서 실행된 시간이며, 가상 CPU가 프로그램을 실행하는 데 걸린
시간이 아니다. 또한 `sim_inst_rate`도 대상 CPU의 클럭 성능이나 IPC로
해석하면 안 된다.

<a name="section-1-3"></a>

### 1.3 Sim-Cache 실행 형식

기본 실행 형식은 다음과 같다.

``` bash
./sim-cache [시뮬레이터 옵션] [실행 파일] [프로그램 인자]
```

본 프로젝트에서 사용한 핵심 옵션은 다음과 같다.

| 옵션                     | 의미                                         |
|:-------------------------|:---------------------------------------------|
| `-redir:sim`             | 시뮬레이터 설정 및 통계를 지정한 파일에 저장 |
| `-max:inst`              | 최대 실행 명령어 수 지정                     |
| `-cache:il1`             | L1 명령어 캐시 구성                          |
| `-cache:il2`             | L2 명령어 캐시 구성                          |
| `-cache:dl1`             | L1 데이터 캐시 구성                          |
| `-cache:dl2`             | L2 데이터 캐시 구성                          |
| `-seed`                  | 난수 시드 지정                               |
| `-tlb:itlb`, `-tlb:dtlb` | 명령어 및 데이터 TLB 구성                    |

캐시 구성 문자열은 다음 형식이다.

``` text
name:nsets:bsize:assoc:repl
```

| 파라미터 | 의미                 |
|:---------|:---------------------|
| `name`   | 캐시 이름            |
| `nsets`  | 캐시 세트 수         |
| `bsize`  | 캐시 블록 크기(Byte) |
| `assoc`  | 연관도(Way 수)       |
| `repl`   | 블록 교체 정책       |

기존 교체 정책은 `l` = LRU, `f` = FIFO, `r` = Random이다. 제4장에서는
소스코드를 수정하여 `m` = MRU 정책을 추가한다.

예를 들어 다음 설정은 256 sets, 32 B block, 2-way, LRU를 의미한다.

``` bash
-cache:dl1 dl1:256:32:2:l
```

이때 데이터 용량은 다음과 같이 계산된다.

Cache Capacity (Byte) = number of sets × block size × associativity

256 × 32 B × 2 = 16,384 B = 16 KiB

<a name="section-1-4"></a>

### 1.4 주요 캐시 성능 지표

| 지표           | 의미             | 해석                                                     |
|:---------------|:-----------------|:---------------------------------------------------------|
| `accesses`     | 캐시 접근 횟수   | 해당 캐시가 요청받은 총 횟수                             |
| `hits`         | 캐시 적중 횟수   | 요청 데이터가 캐시에 존재한 횟수                         |
| `misses`       | 캐시 미스 횟수   | 요청 데이터가 캐시에 존재하지 않은 횟수                  |
| `miss_rate`    | 미스율           | `misses / accesses`                                      |
| `replacements` | 교체 횟수        | 유효한 기존 블록을 새 블록으로 교체한 횟수               |
| `writebacks`   | 쓰기 되돌림 횟수 | dirty block이 교체될 때 다음 메모리 계층으로 기록된 횟수 |
| `repl_rate`    | 교체율           | `replacements / accesses`                                |
| `wb_rate`      | writeback 비율   | `writebacks / accesses`                                  |

본 보고서에서는 추가로 명령어 수에 대한 미스 발생 빈도를 비교하기 위해
MPKI(Misses Per Kilo Instructions)를 계산하였다.

MPKI = (L1D misses / executed instructions) × 1,000

MPKI는 명령어 1,000개당 발생한 L1D 미스 횟수이다. 두 프로그램의 데이터
접근 횟수가 서로 다를 수 있으므로, 단순 미스율과 함께 MPKI를 비교하면
명령어 실행량 기준의 미스 빈도를 확인할 수 있다.

L2D 미스율은 다음과 같이 계산된다.

L2D Local Miss Rate = DL2 misses / DL2 accesses

L2D 지역 미스율의 분모는 L2D에 실제로 들어온 접근 횟수이다. 따라서 L1D
미스율과 분모가 다르며, 두 값을 동일한 의미의 지표로 직접 비교해서는 안
된다.

<a name="section-1-5"></a>

### 1.5 SimpleScalar 소스코드 구조 분석

SimpleScalar 3.0의 캐시 동작은 시뮬레이터별 실행 제어 코드와 공통 캐시
모듈로 나뉜다. 본 보고서에서는 공개 SimpleScalar 3.0 소스 구조를
기준으로 주요 파일과 함수의 역할을 분석하였다.

| 파일                 | 주요 역할                                                                          |
|:---------------------|:-----------------------------------------------------------------------------------|
| `sim-cache.c`        | sim-cache의 실행 옵션 등록, 캐시 구성 확인, 캐시·TLB 초기화 및 시뮬레이션별 제어   |
| `cache.c`            | 캐시 생성, 태그 검색, hit/miss 처리, 블록 교체, dirty block writeback 및 통계 처리 |
| `cache.h`            | 캐시 구조체, 캐시 블록 및 세트 자료구조, 함수 인터페이스와 교체 정책 선언          |
| `stats.c`, `stats.h` | 시뮬레이션 통계의 등록, 저장 및 출력 지원                                          |

<a name="section-1-5-1"></a>

#### 1.5.1 시뮬레이터 옵션 설정: `sim-cache.c`

`sim-cache.c`의 `sim_reg_options()`는 `-max:inst`, `-cache:dl1`,
`-cache:dl2`, `-cache:il1`, `-cache:il2` 등의 옵션을 등록한다. 사용자가
명령어 창에서 지정한 캐시 문자열은 `sim_check_options()` 등의 설정 검증
과정을 거쳐 캐시 초기화에 사용된다.

즉, 사용자가 입력하는 다음 명령은 단순한 출력 옵션이 아니라 시뮬레이터
내부에서 사용할 캐시 구조를 지정한다.

``` bash
-cache:dl1 dl1:256:32:2:l
```

<a name="section-1-5-2"></a>

#### 1.5.2 캐시 생성 및 동작: `cache.c`

`cache.c`의 주요 함수는 다음과 같다.

- `cache_create()`: 세트 수, 블록 크기, 연관도, 교체 정책 등을 받아 캐시
  자료구조를 생성한다.
- `cache_access()`: 주소에 대응하는 세트와 태그를 확인하고 캐시 hit 또는
  miss를 처리한다.
- `cache_char2policy()`: `l`, `f`, `r` 문자를 LRU, FIFO, Random 정책으로
  변환한다.
- `cache_reg_stats()`: 접근, hit, miss, replacement, writeback 등의
  통계를 등록한다.

캐시 접근의 기본 흐름은 다음과 같이 정리할 수 있다.

1.  메모리 주소에서 tag, set index, block offset을 계산한다.
2.  해당 set에서 tag가 일치하고 valid 상태인 블록을 검색한다.
3.  블록이 존재하면 hit로 처리하고 hit 통계를 갱신한다.
4.  블록이 존재하지 않으면 miss로 처리한다.
5.  교체 정책에 따라 희생 블록(victim block)을 선택한다.
6.  희생 블록이 dirty 상태이면 다음 계층으로 writeback을 수행한다.
7.  요청한 블록을 캐시에 적재하고 이후 접근에 대비한다.

LRU는 최근 사용 이력을 반영하고, FIFO는 블록이 들어온 순서를 기준으로
교체한다. Random은 후보 way 중 하나를 난수로 선택한다.
`cache_access()`의 교체 처리 부분에서 각 정책에 따라 victim을 결정한다.

<a name="section-1-5-3"></a>

#### 1.5.3 소스코드 확인 명령

실습 환경의 `simplesim-3.0` 디렉터리에서 다음 명령으로 주요 함수의
위치를 확인할 수 있다.

``` bash
cd ~/simplescalar/simplesim-3.0

grep -nE 'sim_reg_options|sim_check_options|sim_reg_stats' sim-cache.c

grep -nE 'cache_create|cache_access|cache_char2policy|cache_reg_stats' cache.c
```

제3장에서는 기존 캐시 구성 파라미터를 변경하여 동작을 비교하고,
제4장에서는 `cache.h`와 `cache.c`를 직접 수정하여 새로운 MRU 교체 정책을
구현하고 추가 실험을 수행한다.

------------------------------------------------------------------------

<a name="section-2"></a>

## 2. SimpleScalar 설치 및 실행 과정에 대한 설명

<a name="section-2-1"></a>

### 2.1 실습 환경

| 항목               | 구성                           |
|:-------------------|:-------------------------------|
| Host OS            | Windows                        |
| 가상화 프로그램    | VMware Workstation             |
| Guest OS           | Ubuntu 22.04 (64-bit)          |
| 시뮬레이터         | SimpleScalar 3.0               |
| Target             | Alpha (`sslittle-na-sstrix`)   |
| 설치 디렉터리      | `~/simplescalar`               |
| 실험 디렉터리      | `~/simplescalar/simplesim-3.0` |
| 결과 저장 디렉터리 | `~/simplescalar/results`       |

모든 Linux 명령어는 Windows의 명령 프롬프트가 아니라 VMware에서 실행
중인 Ubuntu 가상머신의 터미널에 입력하였다.

<a name="section-2-2"></a>

### 2.2 필수 패키지 설치

Ubuntu에서 패키지 목록을 갱신하고 컴파일러와 라이브러리를 설치하였다.

``` bash
sudo apt update

sudo apt install -y bison flex gzip gcc-multilib libz1 libncurses5 libbz2-1.0 make
```

해당 패키지는 SimpleScalar의 소스코드 컴파일 및 실행에 필요한
라이브러리와 도구를 제공한다.

<a name="section-2-3"></a>

### 2.3 설치 디렉터리 및 압축 파일 준비

홈 디렉터리에 `simplescalar` 디렉터리를 생성하고 LMS에서 제공한 설치
파일을 배치하였다.

``` bash
mkdir -p ~/simplescalar
cd ~/simplescalar
```

사용한 설치 파일은 다음과 같다.

- `simplesim-3v0e.tgz`
- `simpleutils-2.0d.tar.gz`

<a name="section-2-4"></a>

### 2.4 환경 변수 설정

`~/.bashrc` 파일에 다음 환경 변수를 추가하였다.

``` bash
HOST=i386-pc-linux
IDIR=/home/<user ID>/simplescalar
TARGET=sslittle-na-sstrix
```

`<user ID>`는 Ubuntu 계정명으로 대체한다. 설정을 저장한 후 다음 명령어로
현재 터미널에 적용하였다.

``` bash
source ~/.bashrc

echo $HOST $IDIR $TARGET
```

환경 변수를 통해 설치 경로, 호스트 시스템 정보, SimpleScalar의 타깃
아키텍처를 일관되게 지정할 수 있다.

<a name="section-2-5"></a>

### 2.5 simpleutils 설치

설치 파일을 압축 해제한 뒤 `binutils-2.5.2` 디렉터리에서 환경 설정과
컴파일을 수행하였다.

``` bash
cd "$IDIR"

tar xf simplesim-3v0e.tgz
tar xf simpleutils-2.0d.tar.gz

cd binutils-2.5.2

./configure --host=$HOST --target=$TARGET --with-gnu-as --with-gnu-ld --prefix=$IDIR

make all
make install
```

정상적으로 설치되면 `$IDIR` 아래에 `bin` 디렉터리가 생성된다.

<a name="section-2-6"></a>

### 2.6 simplesim 설치 및 실행 검증

다음 명령으로 Alpha 타깃을 설정하고 시뮬레이터를 컴파일하였다.

``` bash
cd "$IDIR/simplesim-3.0"

make config-alpha
make
```

컴파일 후 `sim-safe`를 이용하여 정상 실행 여부를 확인하였다.

``` bash
./sim-safe tests/bin/test-math
```

오류 없이 실행 결과가 출력되면 SimpleScalar 설치 및 기본 실행 환경이
준비된 것이다.

<a name="section-2-7"></a>

### 2.7 Benchmark 설치

LMS에서 제공한 `benchmark.tar`를 `$IDIR` 디렉터리에서 압축 해제하였다.

``` bash
cd "$IDIR"

tar xf benchmark.tar

ls benchmark/gzip
ls benchmark/mcf
```

본 실험에서 사용한 벤치마크는 다음과 같다.

| Benchmark | 분류    | 설명                         | 실행 파일         | 입력 파일        |
|:----------|:--------|:-----------------------------|:------------------|:-----------------|
| gzip      | Integer | 데이터 압축                  | `gzip00.peak.ev6` | `input.combined` |
| mcf       | Integer | 최소 비용 네트워크 흐름 문제 | `mcf00.peak.ev6`  | `inp.in`         |

gzip은 입력 파일 뒤에 `60`이라는 프로그램 인자를 추가하여 실행하였다.
mcf는 `inp.in`을 프로그램 인자로 전달하였다.

<a name="section-2-8"></a>

### 2.8 실험 결과 저장 구조

실험 결과를 별도로 저장하기 위해 다음 디렉터리를 생성하였다.

``` bash
cd "$IDIR"

mkdir -p results
```

각 실험은 `-redir:sim` 옵션으로 결과를 개별 텍스트 파일에 저장하였다. 이
방식으로 원본 결과를 보존하고, 이후 `grep` 명령어를 사용해 필요한 통계를
추출하였다.

------------------------------------------------------------------------

<a name="section-3"></a>

## 3. SimpleScalar 실습 결과 제시 및 결과 분석

<a name="section-3-1"></a>

### 3.1 실험 목적

본 실험의 목적은 L1 데이터 캐시의 구성 요소가 프로그램의 캐시 미스에
미치는 영향을 확인하는 것이다. 캐시 용량, 블록 크기, 연관도, 교체 정책을
변경하고, gzip과 mcf에서 나타나는 결과를 비교하였다.

특히 동일한 캐시 용량을 유지하면서 블록 크기 또는 연관도를 변경하는
실험을 구성하여, 단순히 캐시 크기가 증가해서 나타나는 효과와 캐시 구조가
달라져 발생하는 효과를 구분하고자 하였다.

<a name="section-3-2"></a>

### 3.2 실험에 사용한 벤치마크

| Benchmark | 프로그램 특성 | 입력 파일        | 실험 명령어                         |
|:----------|:--------------|:-----------------|:------------------------------------|
| gzip      | 데이터 압축   | `input.combined` | `gzip00.peak.ev6 input.combined 60` |
| mcf       | 조합 최적화   | `inp.in`         | `mcf00.peak.ev6 inp.in`             |

두 프로그램 모두 동일한 SimpleScalar 환경에서 실행하였다. 각 실험의 최대
실행 명령어 수는 **100,000,000개**로 설정하였다.

<a name="section-3-3"></a>

### 3.3 실험 통제 조건

L1D 이외의 캐시 설정은 다음과 같이 고정하였다.

| 캐시           | 구성              |  용량   | 교체 정책 |
|:---------------|:------------------|:-------:|:----------|
| L1 Instruction | `il1:128:64:1:l`  |  8 KiB  | LRU       |
| L2 Instruction | `il2:128:64:4:l`  | 32 KiB  | LRU       |
| L2 Data        | `dl2:1024:64:2:l` | 128 KiB | LRU       |
| L1 Data 기준   | `dl1:256:32:2:l`  | 16 KiB  | LRU       |

공통 조건은 다음과 같다.

- Simulator: `sim-cache`
- 최대 실행 명령어 수: 100,000,000
- Random seed: 1 (SimpleScalar 기본 설정)
- 벤치마크: gzip, mcf
- 변경 대상: L1 Data Cache의 용량, 블록 크기, 연관도, 교체 정책

<a name="section-3-4"></a>

### 3.4 L1 Data Cache 실험 구성

| 실험 ID | Sets | Block Size | Way | 정책   | 총 용량 |
|:--------|-----:|-----------:|----:|:-------|:-------:|
| size8   |  128 |       32 B |   2 | LRU    |  8 KiB  |
| base    |  256 |       32 B |   2 | LRU    | 16 KiB  |
| size32  |  512 |       32 B |   2 | LRU    | 32 KiB  |
| block16 |  512 |       16 B |   2 | LRU    | 16 KiB  |
| block64 |  128 |       64 B |   2 | LRU    | 16 KiB  |
| way1    |  512 |       32 B |   1 | LRU    | 16 KiB  |
| way4    |  128 |       32 B |   4 | LRU    | 16 KiB  |
| fifo    |  256 |       32 B |   2 | FIFO   | 16 KiB  |
| random  |  256 |       32 B |   2 | Random | 16 KiB  |

용량 변경 실험에서는 블록 크기와 연관도를 고정하고 세트 수를 변경하였다.
블록 크기 변경 실험에서는 전체 용량을 16 KiB로 유지하였으며, 연관도 변경
실험에서도 동일하게 16 KiB를 유지하였다.

다만 블록 크기와 연관도 실험에서는 세트 수도 함께 바뀐다. 따라서 결과는
해당 캐시 구성 전체의 효과이며, 주소 매핑까지 완전히 동일하게 유지한
순수한 단일 변수 실험은 아니라는 점을 고려해야 한다.

<a name="section-3-5"></a>

### 3.5 기존 캐시 구성 실험 결과

제3장의 기존 캐시 구성 비교 실험 18회는 100,000,000개 명령어를 기준으로 비교하였다.
`DL1 Miss Rate`와 `DL2 Local Miss Rate`는 원본 로그의 소수 형태를
백분율로 환산하였다.

<a name="section-3-5-1"></a>

#### 3.5.1 Gzip 결과

| 구성    | L1D 미스율 (%) | L1D 미스 수 | L1D MPKI | L2D 지역 미스율 (%) | DL1 Writeback 수 |
|:--------|:--------------:|:-----------:|---------:|:-------------------:|:-----------------|
| 기준    |      9.41      |  4,916,985  |    49.17 |        32.17        | 2,504,585        |
| size8   |      9.56      |  4,995,993  |    49.96 |        31.59        | 2,550,741        |
| size32  |      9.20      |  4,807,641  |    48.08 |        32.93        | 2,464,742        |
| block16 |     17.02      |  8,889,584  |    88.90 |        17.83        | 4,561,865        |
| block64 |      5.62      |  2,936,362  |    29.36 |        53.95        | 1,480,422        |
| way1    |      9.64      |  5,034,084  |    50.34 |        31.42        | 2,563,961        |
| way4    |      9.39      |  4,905,664  |    49.06 |        32.28        | 2,493,176        |
| fifo    |      9.50      |  4,963,761  |    49.64 |        31.88        | 2,533,142        |
| random  |      9.52      |  4,973,240  |    49.73 |        31.84        | 2,538,118        |

<a name="section-3-5-2"></a>

#### 3.5.2 MCF 결과

| 구성    | L1D 미스율 (%) | L1D 미스 수 | L1D MPKI | L2D 지역 미스율 (%) | DL1 Writeback 수 |
|:--------|:--------------:|:-----------:|---------:|:-------------------:|:-----------------|
| 기준    |      8.15      |  6,151,543  |    61.52 |        25.03        | 6,143,228        |
| size8   |      8.16      |  6,157,397  |    61.57 |        25.00        | 6,145,596        |
| size32  |      8.14      |  6,142,102  |    61.42 |        25.09        | 6,139,522        |
| block16 |     16.26      | 12,264,748  |   122.65 |        12.56        | 12,261,105       |
| block64 |      4.10      |  3,090,955  |    30.91 |        49.84        | 3,078,812        |
| way1    |      8.30      |  6,261,591  |    62.62 |        24.71        | 6,187,077        |
| way4    |      8.14      |  6,141,292  |    61.41 |        25.06        | 6,139,734        |
| fifo    |      8.18      |  6,168,025  |    61.68 |        25.00        | 6,145,220        |
| random  |      8.19      |  6,177,943  |    61.78 |        24.96        | 6,152,742        |

MPKI는 업로드된 로그의 `dl1.misses`와 `sim_num_insn`을 이용해
계산하였다. 예를 들어 gzip 기준 구성은 다음과 같다.

MPKI = (4,916,985 / 100,000,000) × 1,000 = 49.17

<a name="section-3-6"></a>

### 3.6 실험 1: 캐시 용량 변화

캐시 용량을 8 KiB, 16 KiB, 32 KiB로 변경하였다. 블록 크기는 32 B,
연관도는 2-way, 교체 정책은 LRU로 고정하였다.

| L1D 용량 | Gzip 미스율 (%) | Gzip MPKI | MCF 미스율 (%) | MCF MPKI |
|:--------:|:---------------:|----------:|:--------------:|---------:|
|  8 KiB   |      9.56       |     49.96 |      8.16      |    61.57 |
|  16 KiB  |      9.41       |     49.17 |      8.15      |    61.52 |
|  32 KiB  |      9.20       |     48.08 |      8.14      |    61.42 |

<figure>
<img width="1108" height="661" alt="image" src="https://github.com/user-attachments/assets/97ef4b38-284c-450b-ad88-93a8a8857a3d" />

<figcaption aria-hidden="true">그림 1. 캐시 용량에 따른 L1D
미스율</figcaption>
</figure>

**결과 분석**

Gzip은 캐시 용량이 8 KiB에서 32 KiB로 증가함에 따라 미스율이 9.56%에서
9.20%로 감소하였다. 16 KiB 기준 구성의 9.41%와 비교하면 32 KiB 구성은
0.21%p 낮은 수치이다.

반면 MCF는 8 KiB에서 8.16%, 16 KiB에서 8.15%, 32 KiB에서 8.14%로 거의
차이가 없었다. 본 실험에서 사용한 8~32 KiB 범위에서는 MCF의 L1D 미스율이
캐시 용량 변화에 크게 반응하지 않았다.

이 결과는 두 프로그램의 메모리 접근 패턴이 서로 다를 수 있음을 보여준다.
캐시 용량이 증가하더라도 해당 작업 부하에서 재사용되는 데이터가 충분히
늘어나지 않으면 미스율 개선 폭은 작을 수 있다. 다만 이 결과만으로 MCF의
전체 작업 집합 크기나 미스 종류를 확정할 수는 없다.

<a name="section-3-7"></a>

### 3.7 실험 2: 캐시 블록 크기 변화

전체 L1D 용량을 16 KiB로 고정하고 블록 크기를 16 B, 32 B, 64 B로
변경하였다.

| 블록 크기 | Gzip 미스율 (%) | Gzip MPKI | MCF 미스율 (%) | MCF MPKI |
|:---------:|:---------------:|----------:|:--------------:|---------:|
|   16 B    |      17.02      |     88.90 |     16.26      |   122.65 |
|   32 B    |      9.41       |     49.17 |      8.15      |    61.52 |
|   64 B    |      5.62       |     29.36 |      4.10      |    30.91 |

<figure>
<img width="1105" height="650" alt="image" src="https://github.com/user-attachments/assets/3cddc7d2-62ef-4c5b-b941-70438396e5bb" />

<figcaption aria-hidden="true">그림 2. 블록 크기에 따른 L1D
미스율</figcaption>
</figure>

**결과 분석**

블록 크기 변화는 네 가지 실험 중 가장 큰 차이를 보였다.

- Gzip: 16 B에서 17.02%, 32 B에서 9.41%, 64 B에서 5.62%
- MCF: 16 B에서 16.26%, 32 B에서 8.15%, 64 B에서 4.10%

16 B에서 64 B로 증가할 때 Gzip의 미스율은 약 **67.0%**, MCF의 미스율은
약 **74.8%** 감소하였다.

이 결과는 공간적 지역성(Spatial Locality)으로 설명할 수 있다. 프로그램이
특정 주소를 접근한 뒤 인접한 주소를 연속적으로 접근하는 경우, 큰 블록을
한 번 적재하면 주변 데이터도 함께 캐시에 들어온다. 그 결과 이후 인접
주소 접근에서 추가적인 미스가 발생할 가능성이 낮아진다.

다만 블록 크기가 커지면 동일한 캐시 용량에 저장할 수 있는 블록의 수는
감소한다. 따라서 공간적 지역성이 낮은 프로그램에서는 큰 블록이 오히려
불리할 수 있다. 본 실험에서는 gzip과 mcf 모두 64 B 블록에서 가장 낮은
L1D 미스율을 보였지만, 이를 모든 프로그램에 일반화할 수는 없다.

<a name="section-3-7-1"></a>

#### 3.7.1 L2D 지역 미스율과의 관계

블록 크기를 변경했을 때 L2D 지역 미스율은 다음과 같이 나타났다.

| 블록 크기 | Gzip L2D 미스율 (%) | MCF L2D 미스율 (%) |
|:---------:|:-------------------:|:------------------:|
|   16 B    |        17.83        |       12.56        |
|   32 B    |        32.17        |       25.03        |
|   64 B    |        53.95        |       49.84        |

<figure>
<img width="1104" height="657" alt="image" src="https://github.com/user-attachments/assets/44feb302-158b-4f34-b931-2aea140f4a61" />

<figcaption aria-hidden="true">그림 3. 블록 크기에 따른 L2D 지역
미스율</figcaption>
</figure>

L1D 블록 크기가 커질수록 L1D 미스율은 감소했지만, L2D 지역 미스율은
증가하는 경향을 보였다. 64 B 구성에서는 Gzip 53.95%, MCF 49.84%로
나타났다.

이는 L1D에서 발생한 미스가 L2D 접근으로 이어지는 과정에서 요청의 수와
주소 패턴이 바뀌기 때문이다. L2D 지역 미스율은 L2D에 들어온 요청 중
미스가 차지하는 비율이므로, 그 값이 높아졌다고 해서 L2D의 절대 미스
횟수나 DRAM 접근량도 반드시 증가했다고 결론 내릴 수는 없다. 전체 L2D
접근 횟수와 미스 횟수가 모든 구성에 대해 함께 제시되어 있지 않으므로, 이
부분은 지역 미스율의 변화로 한정하여 해석하였다.

<a name="section-3-7-2"></a>

#### 3.7.2 Writeback 횟수와 데이터 전송량

L1D의 `writebacks`는 교체되는 블록이 dirty 상태일 때 다음 메모리
계층으로 기록된 횟수이다. 블록 크기가 다르면 writeback 횟수만으로 데이터
전송량을 직접 비교하기 어렵다.

따라서 다음과 같이 블록 크기를 곱해 DL1 writeback 데이터량을 계산하였다.

DL1 Writeback Data Volume (Byte) = DL1 writebacks × block size

| 블록 크기 | Gzip Writeback 수 | Gzip 전송량 (MB) | MCF Writeback 수 | MCF 전송량 (MB) |
|:---------:|:-----------------:|:----------------:|:----------------:|:---------------:|
|   16 B    |     4,561,865     |      72.99       |    12,261,105    |     196.18      |
|   32 B    |     2,504,585     |      80.15       |    6,143,228     |     196.58      |
|   64 B    |     1,480,422     |      94.75       |    3,078,812     |     197.04      |

<figure>
<img width="1106" height="655" alt="image" src="https://github.com/user-attachments/assets/8c787996-5e13-4899-b927-d730ded7b08d" />

<figcaption aria-hidden="true">그림 4. 블록 크기에 따른 DL1 writeback
데이터량</figcaption>
</figure>

Gzip은 16 B에서 64 B로 변경할 때 writeback 횟수는 감소했지만, 계산된
전송 데이터량은 72.99 MB에서 94.75 MB로 증가하였다. MCF의 경우에는 세
구성 모두 약 196~197 MB 수준으로 큰 차이가 없었다.

따라서 writeback 횟수의 감소가 곧바로 전송 데이터량의 감소를 의미하지는
않는다. 블록 크기와 함께 해석해야 한다. 위 데이터량은 DL1에서 다음
계층으로 writeback되는 블록 크기를 곱해 산출한 값이며, 전체 메모리
시스템의 모든 읽기·쓰기 트래픽을 의미하지는 않는다.

<a name="section-3-8"></a>

### 3.8 실험 3: 캐시 연관도 변화

전체 L1D 용량을 16 KiB로 고정하고 연관도를 1-way, 2-way, 4-way로
변경하였다.

| 연관도 | Gzip 미스율 (%) | Gzip MPKI | MCF 미스율 (%) | MCF MPKI |
|:------:|:---------------:|----------:|:--------------:|---------:|
| 1-way  |      9.64       |     50.34 |      8.30      |    62.62 |
| 2-way  |      9.41       |     49.17 |      8.15      |    61.52 |
| 4-way  |      9.39       |     49.06 |      8.14      |    61.41 |

<figure>
<img width="1102" height="655" alt="image" src="https://github.com/user-attachments/assets/a25dde01-324d-4471-b805-d7f753cc8456" />

<figcaption aria-hidden="true">그림 5. 연관도에 따른 L1D
미스율</figcaption>
</figure>

**결과 분석**

Gzip은 1-way에서 9.64%, 2-way에서 9.41%, 4-way에서 9.39%를 기록하였다.
MCF는 각각 8.30%, 8.15%, 8.14%로 나타났다.

연관도가 증가하면 동일한 세트에 매핑되는 여러 블록을 동시에 보관할 수
있으므로, 특정 세트에 접근이 집중될 때 발생하는 충돌 미스를 줄일
가능성이 있다. 본 실험에서도 1-way보다 4-way에서 두 벤치마크의 미스율이
낮았다.

그러나 차이는 Gzip 0.25%p, MCF 0.16%p 수준으로 크지 않았다. 따라서 본
실험의 작업 부하에서는 연관도 증가에 따른 개선 효과가 블록 크기 변화보다
작았다.

또한 전체 용량을 유지하기 위해 연관도가 높아질수록 세트 수를 줄였다.
따라서 결과에는 연관도뿐 아니라 주소의 세트 매핑 변화도 함께 반영되어
있다.

<a name="section-3-9"></a>

### 3.9 실험 4: 캐시 교체 정책 변화

기준 구성의 용량, 블록 크기, 연관도를 유지하면서 교체 정책만 LRU, FIFO,
Random으로 변경하였다.

| 교체 정책 | Gzip 미스율 (%) | Gzip MPKI | MCF 미스율 (%) | MCF MPKI |
|:----------|:---------------:|----------:|:--------------:|---------:|
| LRU       |      9.41       |     49.17 |      8.15      |    61.52 |
| FIFO      |      9.50       |     49.64 |      8.18      |    61.68 |
| Random    |      9.52       |     49.73 |      8.19      |    61.78 |

<figure>
<img width="1101" height="648" alt="image" src="https://github.com/user-attachments/assets/3b916725-dfa6-40ac-b464-ea645638fe3c" />

<figcaption aria-hidden="true">그림 6. 교체 정책에 따른 L1D
미스율</figcaption>
</figure>

**결과 분석**

두 벤치마크 모두 LRU가 가장 낮은 미스율을 보였다.

- Gzip: LRU 9.41%, FIFO 9.50%, Random 9.52%
- MCF: LRU 8.15%, FIFO 8.18%, Random 8.19%

LRU는 최근에 사용된 블록을 유지하는 방식이므로 시간적 지역성(Temporal
Locality)이 있는 접근 패턴에 적합할 수 있다. FIFO는 적재 순서만을
기준으로 하므로 최근에 다시 사용된 블록도 먼저 적재되었다는 이유로
교체될 수 있다. Random은 참조 이력을 직접 반영하지 않는다.

다만 세 정책 간 차이는 매우 작았다. 따라서 이 두 벤치마크와 본 실험
범위에서는 LRU가 약간 유리했지만, 교체 정책이 캐시 성능에 미치는 영향이
크다고 단정하기는 어렵다. Random은 시드 1의 결과만 기록되어 있으므로,
다른 난수 시드에서 동일한 순위가 유지되는지도 추가 검증이 필요하다.

<a name="section-3-10"></a>

### 3.10 종합 분석

<a name="section-3-10-1"></a>

#### 3.10.1 변수별 영향 비교

실험 결과를 종합하면, 본 실험 범위에서 L1D 미스율에 가장 큰 영향을 준
변수는 블록 크기였다.

| 변경 요소 | Gzip 관측 결과             | MCF 관측 결과              | 종합 해석                         |
|:----------|:---------------------------|:---------------------------|:----------------------------------|
| 용량      | 8→32 KiB에서 0.36%p 감소   | 0.02%p 감소                | 용량 증가 효과가 제한적           |
| 블록 크기 | 16→64 B에서 11.40%p 감소   | 12.16%p 감소               | 가장 큰 개선 효과                 |
| 연관도    | 1→4 way에서 0.25%p 감소    | 0.16%p 감소                | 충돌 미스 감소 효과가 작게 관찰됨 |
| 교체 정책 | LRU가 FIFO보다 0.09%p 낮음 | LRU가 FIFO보다 0.03%p 낮음 | 정책별 차이가 작음                |

<a name="section-3-10-2"></a>

#### 3.10.2 가장 낮은 미스율을 기록한 구성

| Benchmark | 기준 구성 미스율 | 최저 미스율 구성   | 최저 미스율 | 기준 대비 상대 감소율 |
|:----------|:----------------:|:-------------------|:-----------:|:---------------------:|
| Gzip      |      9.41%       | 64 B / 2-way / LRU |    5.62%    |         40.3%         |
| MCF       |      8.15%       | 64 B / 2-way / LRU |    4.10%    |         49.7%         |

두 벤치마크 모두 16 KiB 용량을 유지한 64 B 블록, 2-way, LRU 구성이 가장
낮은 L1D 미스율을 보였다. 이 구성은 실험한 후보 중에서 가장 좋은 결과를
기록했지만, 모든 프로그램과 캐시 환경에서 최적이라는 의미는 아니다.

<a name="section-3-10-3"></a>

#### 3.10.3 두 벤치마크의 차이

기준 구성에서 Gzip의 L1D 미스율은 9.41%, MCF는 8.15%로 MCF가 낮았다.
하지만 L1D MPKI는 Gzip 49.17, MCF 61.52로 MCF가 더 높았다.

이는 미스율과 MPKI가 서로 다른 관점의 지표이기 때문이다. 미스율은 데이터
캐시 접근 횟수 중 미스가 차지하는 비율이고, MPKI는 명령어 1,000개당
발생한 미스 수이다. 따라서 데이터 접근 빈도가 높은 프로그램은 미스율이
낮더라도 명령어당 미스 횟수는 더 높을 수 있다.

이 결과는 캐시 성능을 평가할 때 단일 미스율만 사용하는 것보다 미스
횟수와 MPKI를 함께 고려하는 것이 유용함을 보여준다.

<a name="section-3-11"></a>

### 3.11 실험의 한계 및 추가 연구 방향

본 실험은 다음과 같은 한계를 가진다.

1.  **벤치마크 범위:** gzip과 mcf 두 프로그램만 사용하였다. 서로 다른
    접근 패턴을 가진 추가 벤치마크를 사용하면 결과의 일반성을 높일 수
    있다.
2.  **실행 구간:** 각 실험은 최대 1억 개 명령어까지만 실행하였다. 전체
    벤치마크 실행 결과와는 차이가 있을 수 있다.
3.  **타이밍 정보 부재:** `sim-cache`는 기능적 캐시 시뮬레이터이므로
    실제 CPI, 사이클, 메모리 지연시간을 직접 측정하지 않았다.
4.  **Random 시드:** Random 정책은 시드 1의 결과만 비교하였다. 여러
    시드로 반복 실행하면 결과의 변동성을 확인할 수 있다.
5.  **미스 종류 분해:** 집계된 통계만으로 compulsory miss, capacity
    miss, conflict miss를 정확히 구분할 수 없다.
6.  **기존 정책 비교 범위:** 제3장은 내장 교체 정책(LRU, FIFO, Random)의
    비교에 한정된다. 소스코드를 수정한 MRU 추가 실험과 그 검증 범위는
    제4장에서 별도로 다룬다.

추가 연구에서는 L2D 용량과 연관도를 변경하고, Random 정책을 여러
시드에서 반복하며, `sim-outorder`를 활용해 타이밍 모델을 포함한 성능
비교를 수행할 수 있다. 이어지는 제4장에서는 `cache.c`의 교체 정책을 직접
수정하여 기존 LRU/FIFO/Random과 MRU를 비교한다.

------------------------------------------------------------------------

<a name="section-4"></a>

## 4. 캐시의 동작 알고리즘 자체를 변경하기 위한 SimpleScalar 소스코드 수정

**추가 실험: MRU(Most Recently Used) 교체 정책 구현 및 성능 분석**

<a name="section-4-1"></a>

### 4.1 실험 목적

기존 실험에서는 SimpleScalar에 내장된 LRU, FIFO, Random 교체 정책을 명령행 옵션으로 선택하여 캐시 성능을 비교하였다. 본 추가 실험에서는 기존 정책의 선택을 넘어 캐시의 블록 교체 로직을 직접 변경하기 위해 `cache.h`와 `cache.c`를 수정하고, 새로운 MRU(Most Recently Used) 교체 정책을 구현하였다.

MRU는 캐시 세트가 가득 찬 경우 가장 최근에 접근한 블록을 교체하는 정책으로, 가장 오랫동안 접근하지 않은 블록을 교체하는 LRU와 반대되는 방식이다. 본 실험의 목적은 동일한 캐시 구성에서 교체 대상 선택 기준만 변경하였을 때 L1 데이터 캐시(L1D)의 미스율, 미스 횟수, MPKI, writeback 및 L2 데이터 캐시(L2D)의 접근 통계가 어떻게 달라지는지 분석하는 것이다.

<a name="section-4-2"></a>

### 4.2 MRU 교체 알고리즘 설계

| 교체 정책       | 교체 대상 선정 기준              | 옵션 |
|:----------------|:---------------------------------|:----:|
| LRU             | 가장 오랫동안 사용되지 않은 블록 | `l`  |
| FIFO            | 가장 먼저 적재된 블록            | `f`  |
| Random          | 무작위로 선택한 블록             | `r`  |
| MRU (직접 구현) | 가장 최근에 사용된 블록          | `m`  |

SimpleScalar의 캐시 세트는 블록의 순서를 관리하기 위해 `way_head`와 `way_tail`을 사용한다. LRU에서는 접근한 블록을 리스트의 앞쪽으로 이동시키고, 교체가 필요하면 뒤쪽 블록을 선택한다. MRU는 동일한 접근 순서 관리 구조를 활용하되 교체 대상의 선정 기준을 반대로 변경하였다.

예를 들어 모든 블록이 유효한 2-way 캐시 세트에서 A에 가장 최근 접근하고 B에는 그보다 이전에 접근한 경우, 새로운 블록 C의 적재 시 LRU는 B를, MRU는 A를 교체한다.

``` text
교체 전:      Head (최근) [ A ] [ B ] Tail (오래전)
LRU 적용:     Head        [ C ] [ A ] Tail    → B 교체
MRU 적용:     Head        [ C ] [ B ] Tail    → A 교체
```

단, 세트에 유효하지 않은 블록(invalid block)이 남아 있다면 이를 먼저 사용하도록 설계하였다. 이는 초기 캐시 적재 과정에서 아직 빈 공간이 있음에도 기존 유효 블록을 불필요하게 제거하는 문제를 방지하기 위한 것이다.

<a name="section-4-3"></a>

### 4.3 SimpleScalar 소스코드 수정 과정

기존 SimpleScalar는 `l`, `f`, `r` 옵션으로 LRU, FIFO, Random 정책을 선택할 수 있다. 본 실험에서는 기존 정책을 삭제하거나 대체하지 않고, `m` 옵션으로 MRU를 추가 선택할 수 있도록 수정하였다. 수정 대상은 `cache.h`와 `cache.c` 두 파일이다. 특히 `cache_access()`의 victim 선택 분기와 Hit 처리 조건을 변경하여 캐시 동작 알고리즘 자체를 확장하였다.

아래 수정 전·후 코드는 실험 당시 안내한 변경 내용과 사용자가 제공한 수정 위치 확인 로그를 바탕으로 재구성한 핵심 코드이다. 실제 수정 파일 전체의 diff를 확보한 것은 아니므로 전체 원본을 그대로 전사한 것으로 해석하지 않는다.

<a name="section-4-3-1"></a>

#### 4.3.1 소스코드 위치 확인 및 편집 준비

Ubuntu 가상머신의 터미널에서 SimpleScalar 설치 디렉터리로 이동한다.

``` bash
cd ~/simplescalar/simplesim-3.0
ls -l cache.c cache.h
```

실제 수정 대상 파일의 경로는 다음과 같다.

``` text
/home/geunwong/simplescalar/simplesim-3.0/
├── cache.h     # 교체 정책 열거형 및 캐시 자료구조 선언
├── cache.c     # 교체 정책 선택 및 실제 캐시 접근·교체 로직
├── sim-cache.c # 캐시 시뮬레이터의 설정 및 실행 처리
└── Makefile    # 컴파일 및 실행 파일 생성
```

원본 복구를 위해 수정 전에 다음 백업 명령을 사용하도록 안내하였다. 백업 파일의 실제 생성 여부는 별도로 확인하지 않았다.

``` bash
cp cache.c cache.c.backup
cp cache.h cache.h.backup
```

이후 텍스트 편집기로 파일을 열고 `Ctrl + F`를 사용하여 아래에 제시한 함수명과 조건문을 검색한 뒤 해당 부분만 수정하고 저장한다.

``` bash
gedit cache.h
gedit cache.c
```

<a name="section-4-3-2"></a>

#### 4.3.2 Step 1 --- 새로운 교체 정책 선언 (`cache.h`)

**검색 위치:** `enum cache_policy`

**수정 전 (주석 생략)**

``` c
enum cache_policy {
  LRU,
  Random,
  FIFO
};
```

**수정 후 (주석 정리)**

``` c
enum cache_policy {
  LRU,
  Random,
  FIFO,
  MRU /* replace the most recently used block in the set */
};
```

기존 `FIFO` 뒤에 쉼표를 추가하고 `MRU`를 새로운 열거형 값으로 등록하였다. 기존 정책의 선언 순서는 유지한다. 이 단계는 MRU를 내부적으로 표현할 수 있도록 하는 자료형 수준의 수정이다. 실제 `grep` 로그에는 MRU 옆에 기존의 `replace the oldest block in the set` 주석이 남아 있었으며, 위 코드는 설명을 위해 해당 주석을 MRU의 정의에 맞게 정리한 것이다. 주석의 수정 여부는 실행 동작에 영향을 주지 않는다.

<a name="section-4-3-3"></a>

#### 4.3.3 Step 2 --- 명령행 옵션 등록 (`cache.c`)

**검색 위치:** `cache_char2policy()` 함수 내부의 `case 'f': return FIFO;`

**수정 전 (해당 분기 발췌)**

``` c
case 'f': return FIFO;
```

**수정 후**

``` c
case 'f': return FIFO;
case 'm': return MRU;
```

기존 정책 변환 분기에 `case 'm': return MRU;`를 추가하였다. 이에 따라 `sim-cache`의 `-cache:dl1 dl1:256:32:2:m` 옵션에서 마지막 문자 `m`이 내부의 MRU 열거형 값으로 변환된다. 기존 `l`, `f`, `r` 옵션은 그대로 유지된다.

<a name="section-4-3-4"></a>

#### 4.3.4 Step 3 --- 정책 이름 출력 등록 (`cache.c`)

**검색 위치:** `cache_config()` 함수 내부의 `cp->policy == FIFO ? "FIFO"`

**수정 전 (해당 조건 발췌)**

``` c
: cp->policy == FIFO ? "FIFO"
```

**수정 후**

``` c
: cp->policy == FIFO ? "FIFO"
: cp->policy == MRU ? "MRU"
```

캐시 설정을 문자열로 출력하는 조건식에 MRU를 추가하였다. 이는 정책 이름을 출력할 때 새로운 열거형 값을 인식하도록 하는 수정이며, 실제 블록 교체 로직은 다음 단계에서 구현한다. 제공된 벤치마크 통계 발췌에는 `MRU` 정책명 출력 줄이 포함되어 있지 않으므로, 정책명 출력 자체가 실행 로그에서 확인되었다고 단정하지 않는다.

<a name="section-4-3-5"></a>

#### 4.3.5 Step 4 --- Cache Miss 발생 시 MRU 교체 알고리즘 구현 (`cache.c`)

**검색 위치:** `cache_access()` 함수 내부의 `switch (cp->policy)`

기존 LRU 및 FIFO 분기는 리스트의 마지막 블록(`way_tail`)을 교체 대상으로 선택한다. LRU는 Hit 시 순서를 갱신하지만 FIFO는 Hit 시 순서를 갱신하지 않으므로 같은 위치를 선택하더라도 의미가 다르다.

**수정 전 (기존 LRU/FIFO 교체 로직 발췌)**

``` c
case LRU:
case FIFO:
  repl = cp->sets[set].way_tail;
  update_way_list(&cp->sets[set], repl, Head);
  break;
```

**수정 후 --- 기존 분기를 유지하고 `default:` 앞에 다음 분기를 추가**

``` c
case MRU:
  {
    /* Search for an invalid block first. */
    for (repl = cp->sets[set].way_head;
         repl;
         repl = repl->way_next)
      {
        if (!(repl->status & CACHE_BLK_VALID))
          break;
      }

    /* If the set is full, select the most recently used block. */
    if (!repl)
      repl = cp->sets[set].way_head;

    /* Move the selected block to the head of the list. */
    update_way_list(&cp->sets[set], repl, Head);
  }
  break;
```

이 부분은 단순히 교체 정책 옵션을 추가하는 것이 아니라 실제 victim 선정 기준을 변경하는 핵심 구현이다. 각 코드의 역할은 다음과 같다.

| 코드                                | 동작 및 수정 이유                                                |
|:-------------------------|:--------------------------------------------|
| `cp->sets[set].way_head`            | 현재 세트의 가장 최근 사용 위치에서 탐색을 시작한다.             |
| `repl = repl->way_next`             | 같은 세트의 다음 블록으로 이동한다.                              |
| `!(repl->status & CACHE_BLK_VALID)` | 유효 비트가 설정되지 않은 빈 블록인지 확인한다.                  |
| `if (!repl)`                        | 빈 블록을 찾지 못한 경우, 즉 세트가 모두 유효한 경우를 판별한다. |
| `repl = cp->sets[set].way_head`     | 세트가 가득 찼을 때 가장 최근 사용 블록을 victim으로 선정한다.   |
| `update_way_list(..., Head)`        | 새로 적재될 블록을 최신 사용 위치로 이동시킨다.                  |

빈 블록이 남아 있으면 이를 우선 사용하고, 모든 블록이 유효할 때만 MRU 기준으로 기존 블록을 제거한다. 이후 dirty block writeback, 새 블록 적재 및 통계 갱신은 기존 공통 캐시 처리 로직을 그대로 사용한다. 따라서 기존 캐시 구조를 유지하면서 교체 대상 선택 알고리즘을 확장한 것이다.

<a name="section-4-3-6"></a>

#### 4.3.6 Step 5 --- Cache Hit 발생 시 최근 사용 순서 갱신 (`cache.c`)

**검색 위치:** `if (blk->way_prev && cp->policy == LRU)`

**수정 전**

``` c
if (blk->way_prev && cp->policy == LRU)
  {
    /* move this block to head of the way (MRU) list */
    update_way_list(&cp->sets[set], blk, Head);
  }
```

**수정 후**

``` c
if (blk->way_prev &&
    (cp->policy == LRU || cp->policy == MRU))
  {
    /* move this block to head of the way (MRU) list */
    update_way_list(&cp->sets[set], blk, Head);
  }
```

기존에는 LRU 정책에서만 Hit가 발생한 블록의 사용 순서를 갱신하였다. 수정 후에는 MRU에서도 같은 갱신 로직을 수행한다. `blk->way_prev`는 해당 블록이 리스트의 맨 앞에 있지 않은지를 확인하는 조건이다. 이미 맨 앞에 있다면 이동할 필요가 없다.

이 변경은 MRU의 정확한 구현에 필수적이다. Miss 시 `way_head`를 교체하도록 변경하더라도 Hit 발생 시 순서를 갱신하지 않으면 가장 최근에 적재된 블록과 가장 최근에 접근한 블록이 서로 달라질 수 있기 때문이다.

<a name="section-4-3-7"></a>

#### 4.3.7 수정된 알고리즘의 동작 흐름

수정된 MRU 교체 알고리즘은 메모리 접근 시 다음과 같은 순서로 동작한다.

1. **메모리 접근 및 태그 비교**

   메모리 접근 요청이 발생하면 해당 주소에 대응하는 캐시 세트를 탐색하고, 세트 내부의 유효한 블록과 태그를 비교하여 Cache Hit 또는 Cache Miss 여부를 판단한다.

2. **Cache Hit 발생 시**

   요청한 블록이 캐시에 존재하면 해당 블록을 `way_head`로 이동시켜 가장 최근에 사용된 블록으로 갱신한다. 이미 `way_head`에 위치한 경우에는 별도의 이동을 수행하지 않는다.

3. **Cache Miss 발생 시**

   대상 세트 내부에 유효하지 않은 블록(Invalid Block)이 존재하는지 확인한다.

   - **빈 블록이 존재하는 경우:** 기존의 유효한 블록을 제거하지 않고 빈 블록을 선택한다.
   - **빈 블록이 존재하지 않는 경우:** MRU 정책에 따라 가장 최근에 사용된 블록인 `way_head`를 교체 대상(Victim Block)으로 선택한다.

4. **Dirty Block 처리**

   교체 대상으로 선택된 유효한 블록이 Dirty 상태인 경우, 변경된 데이터를 하위 메모리 계층으로 전달하는 Writeback을 수행한다. Dirty 상태가 아니라면 Writeback 없이 교체를 진행한다.

5. **새로운 블록 적재 및 사용 순서 갱신**

   요청된 데이터를 선택된 캐시 블록에 적재하고, 해당 블록이 `way_head`에 위치하도록 유지한다. 이를 통해 이후 캐시 접근에서도 가장 최근에 사용된 블록을 식별할 수 있다.

기존 LRU 알고리즘은 `way_tail`에 위치한 가장 오랫동안 사용되지 않은 블록을 교체하지만, 수정된 MRU 알고리즘은 `way_head`에 위치한 가장 최근에 사용된 블록을 교체한다. 따라서 기존 캐시 자료구조와 공통 처리 로직을 유지하면서 블록 교체 대상의 선정 기준을 변경하였다.
위 흐름은 알고리즘의 개념적 순서를 나타낸다. 실제 소스에서는 선택된 블록의 리스트 위치 갱신이 공통 writeback·적재 처리보다 먼저 수행된다.

동일한 세트에 매핑되는 A, B, C 블록과 초기 상태가 비어 있는 2-way 캐시를 가정하면, 다음과 같이 LRU와 MRU의 차이를 설명할 수 있다. 표의 블록 순서는 Head에서 Tail 방향이다.

| 접근 순서 | LRU 상태   | MRU 상태   | 설명                       |
|:----------|:-----------|:-----------|:---------------------------|
| A         | A, 빈 블록 | A, 빈 블록 | 빈 블록에 A 적재           |
| B         | B, A       | B, A       | 빈 블록에 B 적재           |
| A         | A, B       | A, B       | Hit로 A가 최신 위치로 이동 |
| C         | C, A       | C, B       | LRU는 B, MRU는 A를 제거    |

이 표는 수정한 알고리즘의 기대 동작을 설명하기 위한 예시이며, 실제로 별도의 주소 참조열 단위 테스트를 실행한 결과는 아니다.

<a name="section-4-3-8"></a>

#### 4.3.8 수정된 소스코드 재컴파일

파일을 저장한 후 터미널에서 다음 명령을 실행하였다.

``` bash
cd ~/simplescalar/simplesim-3.0
make clean
make
```

`make clean`으로 기존 오브젝트 파일 및 실행 파일을 정리하고, `make`를 실행하여 수정된 `cache.c`를 다시 컴파일하고 새로운 `sim-cache` 실행 파일을 생성하였다. 실제 컴파일 로그의 주요 부분은 다음과 같다(중간 출력 생략).

``` text
gcc `./sysprobe -flags` -DDEBUG -O0 -g -Wall   -c sim-cache.c
gcc `./sysprobe -flags` -DDEBUG -O0 -g -Wall   -c cache.c
...
gcc -o sim-outorder `./sysprobe -flags` -DDEBUG -O0 -g -Wall   sim-outorder.o cache.o bpred.o resource.o ptrace.o main.o syscall.o memory.o regs.o loader.o endian.o dlite.o symbol.o eval.o options.o stats.o eio.o range.o misc.o machine.o libexo/libexo.a `./sysprobe -libs` -lm
my work is done here...
```

컴파일 과정에서 자료형 및 미사용 변수 관련 경고가 출력되었으나, 제공된 로그에서는 빌드 중단 오류가 나타나지 않았으며 최종 완료 메시지가 출력되었다. 이후 수정된 `sim-cache`에서 두 벤치마크의 실행 결과를 확보하였다.

<a name="section-4-3-9"></a>

#### 4.3.9 수정 위치 및 적용 여부 확인

다음 명령으로 MRU 관련 소스코드가 추가된 위치를 확인하였다.

``` bash
grep -n MRU cache.c cache.h
```

**실제 터미널 출력**

``` text
cache.c:412:  case 'm': return MRU;
cache.c:431:      : cp->policy == MRU ? "MRU"
cache.c:586:    case MRU:
cache.c:691:    (cp->policy == LRU || cp->policy == MRU))
cache.c:693:      /* move this block to head of the way (MRU) list */
cache.h:106:  MRU    /* replace the oldest block in the set */
```

| 수정 파일 | 확인 위치 | 변경 내용                                |
|:----------|:----------|:-----------------------------------------|
| `cache.h` | 106행     | MRU 정책 선언                            |
| `cache.c` | 412행     | `m` 옵션을 MRU로 변환                    |
| `cache.c` | 431행     | MRU 정책 이름 출력 분기 추가             |
| `cache.c` | 586행     | MRU 교체 알고리즘 분기 추가              |
| `cache.c` | 691행     | Hit 발생 시 MRU 사용 순서 갱신 조건 추가 |

693행은 기존 리스트 갱신 로직에 포함된 주석이다. `grep` 결과는 수정 위치의 존재를 확인하는 증거이며, 전체 구현의 정확성을 증명하는 단위 테스트를 대신하지는 않는다.

원본 백업 파일이 실제로 남아 있다면 다음 명령으로 전체 변경 내역을 추가 확보할 수 있다. 아래 명령은 재현 및 제출 증빙을 위한 제안이며, 본 보고서 작성 시 실제 diff 결과를 확인한 것은 아니다.

``` bash
diff -u cache.h.backup cache.h
diff -u cache.c.backup cache.c
```

이후 L1D 옵션의 마지막 문자를 `l`에서 `m`으로 변경하고 gzip 및 mcf 실험을 각각 실행하였다. 구체적인 명령과 측정 결과는 다음 절에 제시한다.

<a name="section-4-4"></a>

### 4.4 실험 환경 및 조건

| 항목           | 설정                                        |
|:---------------|:--------------------------------------------|
| 시뮬레이터     | SimpleScalar 3.0, Alpha target, `sim-cache` |
| 실행 환경      | VMware Workstation / Ubuntu 22.04           |
| 벤치마크       | gzip, mcf                                   |
| 실행 명령어 수 | 각 100,000,000개                            |
| L1I            | `il1:128:64:1:l` (8 KiB)                    |
| L2I            | `il2:128:64:4:l` (32 KiB)                   |
| L2D            | `dl2:1024:64:2:l` (128 KiB)                 |
| L1D            | 256 sets × 32 B × 2-way = 16 KiB            |
| 변경 변수      | L1D 교체 정책: LRU → MRU                    |
| MRU 실행 시드  | 1                                           |

기존 LRU 기준 실험과 동일한 캐시 용량, 블록 크기, 연관도 및 벤치마크 입력을 사용하였다. L1D의 교체 정책만 변경하여 교체 알고리즘의 영향을 비교하였다. 기존 18회 실험에 MRU 2회 실험을 추가하였으므로 본 프로젝트의 주요 비교 실험은 총 20회이다(예비 실행 제외).

<a name="section-4-4-1"></a>

#### 4.4.1 실험 재현 명령어

``` bash
cd ~/simplescalar/simplesim-3.0
mkdir -p ~/simplescalar/results

# gzip
./sim-cache \
  -seed 1 \
  -max:inst 100000000 \
  -cache:il1 il1:128:64:1:l \
  -cache:il2 il2:128:64:4:l \
  -cache:dl1 dl1:256:32:2:m \
  -cache:dl2 dl2:1024:64:2:l \
  ../benchmark/gzip/gzip00.peak.ev6 \
  ../benchmark/gzip/input.combined 60 \
  > ~/simplescalar/results/gzip_mru.txt 2>&1

# mcf
./sim-cache \
  -seed 1 \
  -max:inst 100000000 \
  -cache:il1 il1:128:64:1:l \
  -cache:il2 il2:128:64:4:l \
  -cache:dl1 dl1:256:32:2:m \
  -cache:dl2 dl2:1024:64:2:l \
  ../benchmark/mcf/mcf00.peak.ev6 \
  ../benchmark/mcf/inp.in \
  > ~/simplescalar/results/mcf_mru.txt 2>&1
```

<a name="section-4-4-2"></a>

#### 4.4.2 결과 추출 및 확인

실행 결과는 `~/simplescalar/results/gzip_mru.txt`와 `~/simplescalar/results/mcf_mru.txt`에 저장하였다. 다음 명령을 사용하여 실행 명령어 수, 캐시 접근·미스·교체·writeback 통계와 오류 메시지 여부를 확인하였다.

``` bash
for b in gzip mcf; do
    echo "===== $b MRU ====="
    grep -E 'MRU|fatal:|panic:|^sim_num_insn |^dl1\.(accesses|hits|misses|miss_rate|replacements|writebacks) |^dl2\.(accesses|misses|miss_rate) ' \
    ~/simplescalar/results/${b}_mru.txt
done
```

제공된 결과에서 두 벤치마크 모두 `sim_num_insn = 100000000`을 기록하였고, 발췌된 출력에는 `fatal:` 또는 `panic:` 메시지가 나타나지 않았다. 상세 수치는 다음 절에서 분석한다.

<a name="section-4-5"></a>

### 4.5 실험 결과

<a name="section-4-5-1"></a>

#### 4.5.1 MRU 실측 통계

| 측정 항목           |        gzip |         mcf |
|:--------------------|------------:|------------:|
| 실행 명령어 수      | 100,000,000 | 100,000,000 |
| L1D Accesses        |  52,241,150 |  75,434,983 |
| L1D Hits            |  47,024,514 |  69,080,553 |
| L1D Misses          |   5,216,636 |   6,354,430 |
| L1D Miss Rate       |       9.99% |       8.42% |
| L1D Replacements    |   5,216,124 |   6,353,918 |
| L1D Writebacks      |   2,648,859 |   6,229,021 |
| L1D MPKI            |       52.17 |       63.54 |
| L2D Accesses        |   7,865,495 |  12,583,451 |
| L2D Misses          |   2,384,302 |   3,074,605 |
| L2D Local Miss Rate |      30.31% |      24.43% |
| L2D MPKI            |       23.84 |       30.75 |

미스율은 `Misses / Accesses × 100`으로 계산하며, MPKI(Misses Per Kilo Instructions)는 `Misses / 실행 명령어 수 × 1,000`으로 계산하였다. 표의 비율은 소수점 둘째 자리까지 표시하였다.

두 벤치마크에서 `Hits + Misses = Accesses`가 성립하고 실행 명령어 수가 설정값과 일치하였다. 또한 두 경우 모두 `L1D Misses - L1D Replacements = 512`이며, 이는 L1D의 전체 블록 수(256 sets × 2 ways)와 일치한다. 이 결과는 빈 블록을 먼저 채우는 구현과 일관된다. 다만 집계 통계만으로 모든 개별 교체가 MRU 정의에 맞게 이루어졌음을 완전히 증명할 수는 없다.

<a name="section-4-5-2"></a>

#### 4.5.2 기존 교체 정책과의 비교

| 교체 정책 | gzip L1D 미스율 | gzip MPKI | mcf L1D 미스율 |  mcf MPKI |
|:----------|:---------------:|----------:|:--------------:|----------:|
| LRU       |      9.41%      |     49.17 |     8.15%      |     61.52 |
| FIFO      |      9.50%      |     49.64 |     8.18%      |     61.68 |
| Random    |      9.52%      |     49.73 |     8.19%      |     61.78 |
| **MRU**   |    **9.99%**    | **52.17** |   **8.42%**    | **63.54** |

두 벤치마크에서 모두 LRU가 가장 낮은 L1D 미스율을 기록하였으며, FIFO, Random, MRU 순으로 미스율이 증가하였다. MRU는 기존 세 정책보다 많은 미스를 발생시켰다.

<a name="section-4-5-3"></a>

#### 4.5.3 LRU 대비 MRU의 변화량

| 지표                |  gzip LRU |  gzip MRU |   mcf LRU |   mcf MRU |
|:--------------------|----------:|----------:|----------:|----------:|
| L1D Misses          | 4,916,985 | 5,216,636 | 6,151,543 | 6,354,430 |
| L1D Writebacks      | 2,504,585 | 2,648,859 | 6,143,228 | 6,229,021 |
| L2D Local Miss Rate |    32.17% |    30.31% |    25.03% |    24.43% |

| 변화량 (MRU − LRU)            |     gzip |      mcf |
|:------------------------------|---------:|---------:|
| L1D 미스율 차이 (표시값 기준) |  +0.58%p |  +0.27%p |
| L1D 미스 횟수 증가            | +299,651 | +202,887 |
| L1D 미스 횟수 상대 증가율     |   +6.09% |   +3.30% |
| L1D Writeback 증가            | +144,274 |  +85,793 |
| L1D Writeback 상대 증가율     |   +5.76% |   +1.40% |
| L2D 지역 미스율 차이          |  −1.86%p |  −0.60%p |

상대 증가율은 `(MRU 측정값 - LRU 측정값) / LRU 측정값 × 100`으로 산출하였다. 미스율 차이는 표시된 비율을 기준으로 계산하였으므로 원시 접근 횟수에서 직접 계산한 값과 반올림 차이가 있을 수 있다.

<a name="section-4-6"></a>

### 4.6 결과 분석 및 고찰

<a name="section-4-6-1"></a>

#### 4.6.1 시간적 지역성과 교체 정책의 관계

MRU에서 L1D 미스가 증가한 원인으로 시간적 지역성(Temporal Locality)을 고려할 수 있다. 시간적 지역성이란 최근에 참조한 데이터가 가까운 미래에 다시 참조될 가능성이 높은 특성을 의미한다. LRU는 이러한 데이터가 캐시에 유지되도록 하지만, MRU는 세트가 가득 찬 경우 가장 최근에 사용한 블록을 제거한다. 따라서 최근에 참조한 블록이 다시 필요해지는 접근 패턴에서는 MRU가 추가 미스를 유발할 수 있다.

실험 결과 gzip에서는 MRU 적용 시 LRU보다 미스 횟수가 299,651회(6.09%) 증가하였으며, mcf에서는 202,887회(3.30%) 증가하였다. 두 프로그램 모두 LRU가 더 낮은 미스율을 기록했다는 점은 최근 사용 블록을 유지하는 전략이 본 실험의 접근 패턴에 더 적합했음을 시사한다.

다만 실제 메모리 주소 참조 순서나 재사용 거리(reuse distance)를 별도로 측정하지 않았으므로, 시간적 지역성은 관측 결과와 일관되는 원인 해석이지 직접 측정하여 입증한 특성은 아니다. MRU가 모든 프로그램에서 LRU보다 불리하다는 결론 역시 도출할 수 없다.

<a name="section-4-6-2"></a>

#### 4.6.2 벤치마크에 따른 영향 차이

데이터 압축 프로그램인 gzip과 조합 최적화 프로그램인 mcf는 서로 다른 데이터 접근 패턴을 갖는다. 동일한 캐시 구성에서 MRU로 변경했을 때 gzip의 미스 횟수 증가율(6.09%)이 mcf(3.30%)보다 크게 나타났다. 이는 교체 정책의 변경 효과가 프로그램의 메모리 접근 특성에 따라 달라질 수 있음을 보여준다.

또한 MRU에서 mcf의 L1D 미스율(8.42%)은 gzip(9.99%)보다 낮지만, 절대 미스 횟수(6,354,430회)는 gzip(5,216,636회)보다 많다. 동일한 1억 개의 명령어를 실행했음에도 mcf의 L1D 접근 횟수가 75,434,983회로 gzip의 52,241,150회보다 많기 때문이다. MPKI에서도 mcf가 63.54로 gzip의 52.17보다 높다. 따라서 미스율과 절대 미스 횟수, MPKI를 함께 비교해야 한다.

<a name="section-4-6-3"></a>

#### 4.6.3 Writeback 증가와 하위 계층의 접근 부담

MRU 적용 시 gzip의 L1D writeback은 144,274회, mcf는 85,793회 증가하였다. Write-back 캐시에서 수정된(dirty) 블록을 교체하면 하위 계층으로 데이터를 기록해야 한다. MRU로 인해 교체되는 블록의 선택이 달라지고 미스 및 교체가 증가하면서 writeback 횟수도 증가한 것으로 해석할 수 있다.

L1D 블록 크기가 32 B로 동일하므로, `writebacks × 32 B`로 환산한 L1D writeback 데이터량은 gzip에서 약 80.15 MB에서 84.76 MB로, mcf에서 약 196.58 MB에서 199.33 MB로 증가하였다(1 MB = 1,000,000 B). 이는 블록 단위 writeback 데이터량의 추정치이며, 전체 메모리 트래픽이나 DRAM에 직접 기록된 데이터량을 의미하지 않는다.

<a name="section-4-6-4"></a>

#### 4.6.4 L2D 지역 미스율의 해석

MRU 적용 후 L1D 미스율은 증가했지만 L2D 지역 미스율은 gzip에서 32.17% → 30.31%, mcf에서 25.03% → 24.43%로 감소하였다. L2D 지역 미스율의 분모는 L2D 접근 횟수이므로 L1D의 미스율과 직접 비교할 수 없다. L1D 교체 정책이 바뀌면 L2D에 전달되는 미스 및 writeback 요청의 횟수와 순서가 달라지기 때문이다.

특히 gzip의 기존 기준 실험 원시 로그와 MRU 로그를 비교하면 다음과 같다.

| gzip L2D 지표   |       LRU |       MRU |      변화량       |
|:----------------|----------:|----------:|:-----------------:|
| Accesses        | 7,421,570 | 7,865,495 | +443,925 (+5.98%) |
| Misses          | 2,387,705 | 2,384,302 |  −3,403 (−0.14%)  |
| Local Miss Rate |    32.17% |    30.31% |      −1.86%p      |
| MPKI            |     23.88 |     23.84 |       −0.04       |

gzip에서는 L2D 접근 횟수가 증가한 반면 절대 미스 횟수는 거의 동일한 수준에서 소폭 감소하였다. 즉, 지역 미스율 감소가 하위 캐시 접근 부담의 감소를 뜻하지는 않는다. mcf의 기존 LRU 결과는 확보된 자료에 L2D 지역 미스율만 남아 있으므로 절대 L2D 미스 및 접근 횟수의 변화는 단정하지 않았다.

따라서 MRU가 L2D 지역 미스율을 낮췄다는 이유만으로 전체 메모리 계층의 성능이 개선되었다고 평가할 수 없다. L1D 미스, writeback, L2D 접근 횟수 및 절대 미스 횟수를 함께 고려해야 한다.

<a name="section-4-7"></a>

### 4.7 결론 및 한계

본 추가 실험에서는 SimpleScalar의 `cache.h`와 `cache.c`를 직접 수정하여 MRU 교체 정책을 구현하고, 재컴파일한 `sim-cache`에서 gzip과 mcf를 각각 1억 개 명령어까지 실행하였다. 기존 LRU, FIFO, Random과 동일한 L1D 구성에서 비교한 결과, MRU는 두 벤치마크 모두에서 가장 높은 L1D 미스율을 기록하였다. LRU 대비 미스 횟수는 gzip에서 6.09%, mcf에서 3.30% 증가하였고 writeback 횟수도 증가하였다.

이 결과는 동일한 캐시 용량, 블록 크기 및 연관도에서도 교체 대상 선정 방식에 따라 캐시 성능 지표가 달라질 수 있음을 보여준다. 특히 최근 사용 블록을 유지하는 LRU가 본 실험의 두 벤치마크에서 MRU보다 유리한 L1D 미스 특성을 보였다. 기존 옵션의 단순 변경을 넘어 소스코드 수준에서 새로운 정책을 추가하고 정량적으로 비교했다는 점에서 본 실험의 의의가 있다.

본 실험은 두 벤치마크의 초기 1억 개 명령어 구간과 2-way 구성에 한정된다. 컴파일 성공, 정책 관련 코드의 검색 결과, 정상적인 통계 및 빈 블록 적재와 일관되는 수치를 확인하였으나, 전체 수정 파일의 diff 검토 및 제어된 주소 참조열을 이용한 victim 선택 단위 테스트는 수행하지 않았다. 향후에는 `A, B, A, C`와 같이 동일 세트에 매핑되는 주소 참조열을 이용해 LRU는 B, MRU는 A를 교체하는지 확인하고, 연관도 및 벤치마크를 확장하여 정책별 특성을 분석할 수 있다.

또한 `sim-cache`는 기능적 캐시 시뮬레이터이므로 실제 실행시간, CPI 및 사이클 단위 미스 페널티는 측정하지 않았다. 본 실험의 결론은 캐시 접근 통계에 한정되며, 전체 프로세서의 실행 성능을 평가하려면 타이밍 모델을 활용한 추가 실험이 필요하다.

------------------------------------------------------------------------

<a name="section-5"></a>

## 5. 종합 결론

본 프로젝트에서는 SimpleScalar 3.0의 `sim-cache`를 이용하여 Gzip과 MCF
프로그램의 L1 데이터 캐시 성능을 분석하였다. 캐시 용량, 블록 크기,
연관도, 교체 정책을 변경한 기존 18회 실험과 MRU 교체 정책을 직접 구현한
추가 2회 실험을 포함하여 총 20회의 주요 비교 실험을 수행하였고, L1D 미스율과
MPKI, L2D 지역 미스율 및 writeback 통계를 비교하였다.

가장 큰 영향을 미친 요소는 블록 크기였다. 16 B에서 64 B로 블록 크기를
변경했을 때 두 벤치마크의 L1D 미스율이 크게 감소하였다. 이는 인접한
데이터 접근에서 공간적 지역성이 활용될 수 있음을 보여준다. 반면 캐시
용량과 연관도 변경은 상대적으로 작은 개선을 보였으며, 교체 정책 간
차이도 제한적이었다.

추가 실험에서는 `cache.h`와 `cache.c`를 직접 수정하여 MRU 교체 정책을
구현하였다. 동일한 16 KiB, 32 B 블록, 2-way 구성에서 MRU는 기존 LRU,
FIFO, Random보다 높은 L1D 미스율을 기록하였다(gzip 9.99%, mcf 8.42%).
LRU 대비 미스 횟수는 각각 6.09%, 3.30% 증가하였으며 writeback 횟수도
증가하였다. 이는 본 실험의 접근 패턴에서 최근 사용 블록을 유지하는 LRU가
더 유리했음을 시사한다. 다만 개별 victim 선택의 단위 테스트와 전체 diff
검토는 수행하지 않았으므로 구현 검증의 범위에는 한계가 있다.

다만 64 B 블록 구성에서는 L2D 지역 미스율이 높아졌으므로, L1D
미스율만으로 전체 메모리 계층의 효율성을 판단하는 것은 적절하지 않다.
또한 `sim-cache`는 실제 실행 시간과 CPI를 제공하지 않으므로, 본 결과는
캐시 접근 통계에 근거한 비교로 해석해야 한다.

이번 실험을 통해 캐시의 용량뿐 아니라 블록 크기, 연관도, 교체 정책과
같은 설계 요소가 프로그램의 메모리 접근 특성과 함께 고려되어야 함을
확인하였다.

------------------------------------------------------------------------

<a name="appendix-a"></a>

## 부록 A. 실험 재현 명령어

<a name="section-a-1"></a>

### A.1 공통 실행 함수 및 환경 설정

아래 명령은 제3장의 기존 캐시 구성 비교 실험을 재현하기 위한 것이다.
MRU 추가 실험의 재현 명령은 4.4.1절을 참고한다.
`run_cache`는 SimpleScalar 내장 명령이 아니라 현재 Ubuntu 터미널에서
정의하는 Bash 함수이다.

``` bash
cd ~/simplescalar/simplesim-3.0
mkdir -p ../results

MAX_INST=100000000

run_cache() {
    local name="$1"
    local config="$2"
    shift 2

    ./sim-cache \
        -redir:sim "../results/${name}.txt" \
        -max:inst "$MAX_INST" \
        -cache:il1 il1:128:64:1:l \
        -cache:il2 il2:128:64:4:l \
        -cache:dl1 "dl1:${config}" \
        -cache:dl2 dl2:1024:64:2:l \
        "$@" \
        > "../results/${name}.out" \
        2> "../results/${name}.err"
}

GZIP="../benchmark/gzip/gzip00.peak.ev6"
GZIP_INPUT="../benchmark/gzip/input.combined"
MCF="../benchmark/mcf/mcf00.peak.ev6"
MCF_INPUT="../benchmark/mcf/inp.in"
```

<a name="section-a-2"></a>

### A.2 Gzip 실험

``` bash
run_cache gzip_size8 128:32:2:l "$GZIP" "$GZIP_INPUT" 60
run_cache gzip_base 256:32:2:l "$GZIP" "$GZIP_INPUT" 60
run_cache gzip_size32 512:32:2:l "$GZIP" "$GZIP_INPUT" 60

run_cache gzip_block16 512:16:2:l "$GZIP" "$GZIP_INPUT" 60
run_cache gzip_block64 128:64:2:l "$GZIP" "$GZIP_INPUT" 60

run_cache gzip_way1 512:32:1:l "$GZIP" "$GZIP_INPUT" 60
run_cache gzip_way4 128:32:4:l "$GZIP" "$GZIP_INPUT" 60

run_cache gzip_fifo 256:32:2:f "$GZIP" "$GZIP_INPUT" 60
run_cache gzip_random 256:32:2:r "$GZIP" "$GZIP_INPUT" 60
```

<a name="section-a-3"></a>

### A.3 MCF 실험

``` bash
run_cache mcf_size8 128:32:2:l "$MCF" "$MCF_INPUT"
run_cache mcf_base 256:32:2:l "$MCF" "$MCF_INPUT"
run_cache mcf_size32 512:32:2:l "$MCF" "$MCF_INPUT"

run_cache mcf_block16 512:16:2:l "$MCF" "$MCF_INPUT"
run_cache mcf_block64 128:64:2:l "$MCF" "$MCF_INPUT"

run_cache mcf_way1 512:32:1:l "$MCF" "$MCF_INPUT"
run_cache mcf_way4 128:32:4:l "$MCF" "$MCF_INPUT"

run_cache mcf_fifo 256:32:2:f "$MCF" "$MCF_INPUT"
run_cache mcf_random 256:32:2:r "$MCF" "$MCF_INPUT"
```

<a name="section-a-4"></a>

### A.4 결과 확인 명령

``` bash
grep '^sim_num_insn' ../results/gzip_base.txt

grep -E '^(dl1.miss_rate|dl1.misses|dl1.writebacks|dl2.miss_rate)' \
    ../results/gzip_base.txt

grep '^dl1.miss_rate' ../results/*.txt
```

------------------------------------------------------------------------

<a name="references"></a>

## 참고자료

1.  Computer Architecture, Fall 2026, *Performance Analysis of Cache
    Memory using SimpleScalar: Term Project Reference Manual*, pp. 2–24. (과제 평가 기준 및 캐시 설정 방법)
2.  Todd M. Austin, [SimpleScalar 3.0 Official
    Repository](https://github.com/toddmaustin/simplesim-3.0).
3.  [SimpleScalar
    `sim-cache.c`](https://github.com/toddmaustin/simplesim-3.0/blob/master/sim-cache.c).
4.  [SimpleScalar
    `cache.c`](https://github.com/toddmaustin/simplesim-3.0/blob/master/cache.c).
5.  [SimpleScalar
    `cache.h`](https://github.com/toddmaustin/simplesim-3.0/blob/master/cache.h).
6.  기존 실험 결과: `SimpleScalar_Term_Project_Final.md`, `results_summary.csv` 및 기존 터미널 출력 기록(`붙여넣은 텍스트(1).txt`).
7.  추가 실험 결과: 2026년 12월 11일 제공된 MRU 컴파일 로그, `grep -n MRU cache.c cache.h` 출력, `gzip_mru.txt` 및 `mcf_mru.txt`의 통계 발췌.
