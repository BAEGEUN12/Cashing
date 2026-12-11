# SimpleScalar를 활용한 캐시 메모리 성능 분석

**Computer Architecture · Fall 2026 Term Project**  
**팀 구성:** 1인 1조  
**학번:** 22212027  
**이름:** 배 근 웅  
**실험 환경:** VMware Workstation / Ubuntu 22.04 / SimpleScalar 3.0
(Alpha target)  


------------------------------------------------------------------------

## 보고서 요약

본 프로젝트에서는 SimpleScalar 3.0의 `sim-cache`를 이용하여 L1 데이터
캐시(L1D)의 용량, 블록 크기, 연관도, 교체 정책이 캐시 미스에 미치는
영향을 분석하였다. 벤치마크는 정수형 프로그램인 **gzip**과 **mcf**를
사용하였으며, 각 프로그램에서 1억 개 명령어를 실행하여 총 18개의 비교
실험(9개 캐시 구성 × 2개 벤치마크)을 수행하였다.

주요 관찰 결과는 다음과 같다.

- 블록 크기를 16 B에서 64 B로 변경했을 때 L1D 미스율은 gzip에서
  **67.0%**, mcf에서 **74.8%** 감소하였다.
- 캐시 용량을 8 KiB에서 32 KiB로 증가시켰을 때 gzip의 L1D 미스율은
  9.56%에서 9.20%로 감소했지만, mcf에서는 8.16%에서 8.14%로 거의 변하지
  않았다.
- 연관도와 교체 정책의 변화는 두 벤치마크에서 상대적으로 작은 차이를
  보였다.
- 64 B 블록 구성은 실험한 후보 중 가장 낮은 L1D 미스율을 보였으나, 이때
  L2D 지역 미스율은 증가했다. 따라서 L1D 미스율만으로 전체 메모리 계층의
  성능이 개선되었다고 단정할 수 없다.

> **해석 범위:** `sim-cache`는 기능적 캐시 시뮬레이터로, 캐시 접근
> 통계를 제공하지만 실제 프로세서의 실행 시간, CPI, 사이클 단위 미스
> 페널티를 측정하지 않는다. 따라서 본 보고서의 성능 비교는 주로 미스율,
> MPKI, 교체 및 writeback 통계에 근거한다.

------------------------------------------------------------------------

# 1. SimpleScalar 사용법 및 소스코드에 대한 세미나 결과서

## 1.1 SimpleScalar 개요

SimpleScalar는 프로그램의 실행 특성과 마이크로아키텍처 구성 요소를
소프트웨어로 모델링하여 컴퓨터 구조를 분석하는 시뮬레이션 도구 모음이다.
명령어 집합 구조(ISA)와 캐시, 분기 예측기, 파이프라인 등의 모델을
설정하고, 실행 결과를 통계로 확인할 수 있다.

본 과제의 목적은 프로그램을 실행하면서 캐시 구성을 바꾸고, 각 구성에서
발생하는 hit, miss, replacement, writeback 통계를 비교하는 것이다. 이를
위해 두 단계 명령어·데이터 캐시를 설정할 수 있는 `sim-cache`를
사용하였다.

## 1.2 SimpleScalar 주요 시뮬레이터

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

## 1.3 Sim-Cache 실행 형식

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

교체 정책은 `l` = LRU, `f` = FIFO, `r` = Random이다.

예를 들어 다음 설정은 256 sets, 32 B block, 2-way, LRU를 의미한다.

``` bash
-cache:dl1 dl1:256:32:2:l
```

이때 데이터 용량은 다음과 같이 계산된다.

Cache Capacity (Byte) = number of sets × block size × associativity

256 × 32 B × 2 = 16,384 B = 16 KiB

## 1.4 주요 캐시 성능 지표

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

## 1.5 SimpleScalar 소스코드 구조 분석

SimpleScalar 3.0의 캐시 동작은 시뮬레이터별 실행 제어 코드와 공통 캐시
모듈로 나뉜다. 본 보고서에서는 공개 SimpleScalar 3.0 소스 구조를
기준으로 주요 파일과 함수의 역할을 분석하였다.

| 파일                 | 주요 역할                                                                          |
|:---------------------|:-----------------------------------------------------------------------------------|
| `sim-cache.c`        | sim-cache의 실행 옵션 등록, 캐시 구성 확인, 캐시·TLB 초기화 및 시뮬레이션별 제어   |
| `cache.c`            | 캐시 생성, 태그 검색, hit/miss 처리, 블록 교체, dirty block writeback 및 통계 처리 |
| `cache.h`            | 캐시 구조체, 캐시 블록 및 세트 자료구조, 함수 인터페이스와 교체 정책 선언          |
| `stats.c`, `stats.h` | 시뮬레이션 통계의 등록, 저장 및 출력 지원                                          |

### 1.5.1 시뮬레이터 옵션 설정: `sim-cache.c`

`sim-cache.c`의 `sim_reg_options()`는 `-max:inst`, `-cache:dl1`,
`-cache:dl2`, `-cache:il1`, `-cache:il2` 등의 옵션을 등록한다. 사용자가
명령어 창에서 지정한 캐시 문자열은 `sim_check_options()` 등의 설정 검증
과정을 거쳐 캐시 초기화에 사용된다.

즉, 사용자가 입력하는 다음 명령은 단순한 출력 옵션이 아니라 시뮬레이터
내부에서 사용할 캐시 구조를 지정한다.

``` bash
-cache:dl1 dl1:256:32:2:l
```

### 1.5.2 캐시 생성 및 동작: `cache.c`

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

### 1.5.3 소스코드 확인 명령

실습 환경의 `simplesim-3.0` 디렉터리에서 다음 명령으로 주요 함수의
위치를 확인할 수 있다.

``` bash
cd ~/simplescalar/simplesim-3.0

grep -nE 'sim_reg_options|sim_check_options|sim_reg_stats' sim-cache.c

grep -nE 'cache_create|cache_access|cache_char2policy|cache_reg_stats' cache.c
```

본 실험은 캐시 구성 파라미터를 변경하여 동작을 비교한 실험이며,
`cache.c`의 교체 알고리즘 자체를 수정한 실험은 수행하지 않았다. 따라서
소스코드 수정에 따른 추가 가점을 받은 것으로 기술하지 않는다.

------------------------------------------------------------------------

# 2. SimpleScalar 설치 및 실행 과정에 대한 설명

## 2.1 실습 환경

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

## 2.2 필수 패키지 설치

Ubuntu에서 패키지 목록을 갱신하고 컴파일러와 라이브러리를 설치하였다.

``` bash
sudo apt update

sudo apt install -y bison flex gzip gcc-multilib libz1 libncurses5 libbz2-1.0 make
```

해당 패키지는 SimpleScalar의 소스코드 컴파일 및 실행에 필요한
라이브러리와 도구를 제공한다.

## 2.3 설치 디렉터리 및 압축 파일 준비

홈 디렉터리에 `simplescalar` 디렉터리를 생성하고 LMS에서 제공한 설치
파일을 배치하였다.

``` bash
mkdir -p ~/simplescalar
cd ~/simplescalar
```

사용한 설치 파일은 다음과 같다.

- `simplesim-3v0e.tgz`
- `simpleutils-2.0d.tar.gz`

## 2.4 환경 변수 설정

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

## 2.5 simpleutils 설치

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

## 2.6 simplesim 설치 및 실행 검증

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

## 2.7 Benchmark 설치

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

## 2.8 실험 결과 저장 구조

실험 결과를 별도로 저장하기 위해 다음 디렉터리를 생성하였다.

``` bash
cd "$IDIR"

mkdir -p results
```

각 실험은 `-redir:sim` 옵션으로 결과를 개별 텍스트 파일에 저장하였다. 이
방식으로 원본 결과를 보존하고, 이후 `grep` 명령어를 사용해 필요한 통계를
추출하였다.

------------------------------------------------------------------------

# 3. SimpleScalar 실습 결과 제시 및 결과 분석

## 3.1 실험 목적

본 실험의 목적은 L1 데이터 캐시의 구성 요소가 프로그램의 캐시 미스에
미치는 영향을 확인하는 것이다. 캐시 용량, 블록 크기, 연관도, 교체 정책을
변경하고, gzip과 mcf에서 나타나는 결과를 비교하였다.

특히 동일한 캐시 용량을 유지하면서 블록 크기 또는 연관도를 변경하는
실험을 구성하여, 단순히 캐시 크기가 증가해서 나타나는 효과와 캐시 구조가
달라져 발생하는 효과를 구분하고자 하였다.

## 3.2 실험에 사용한 벤치마크

| Benchmark | 프로그램 특성 | 입력 파일        | 실험 명령어                         |
|:----------|:--------------|:-----------------|:------------------------------------|
| gzip      | 데이터 압축   | `input.combined` | `gzip00.peak.ev6 input.combined 60` |
| mcf       | 조합 최적화   | `inp.in`         | `mcf00.peak.ev6 inp.in`             |

두 프로그램 모두 동일한 SimpleScalar 환경에서 실행하였다. 각 실험의 최대
실행 명령어 수는 **100,000,000개**로 설정하였다.

## 3.3 실험 통제 조건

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

## 3.4 L1 Data Cache 실험 구성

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

## 3.5 전체 실험 결과

모든 주요 실험은 100,000,000개 명령어를 기준으로 비교하였다.
`DL1 Miss Rate`와 `DL2 Local Miss Rate`는 원본 로그의 소수 형태를
백분율로 환산하였다.

### 3.5.1 Gzip 결과

### Gzip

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

### 3.5.2 MCF 결과

### MCF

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

## 3.6 실험 1: 캐시 용량 변화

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

## 3.7 실험 2: 캐시 블록 크기 변화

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

### 3.7.1 L2D 지역 미스율과의 관계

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

### 3.7.2 Writeback 횟수와 데이터 전송량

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

## 3.8 실험 3: 캐시 연관도 변화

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

## 3.9 실험 4: 캐시 교체 정책 변화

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

## 3.10 종합 분석

### 3.10.1 변수별 영향 비교

실험 결과를 종합하면, 본 실험 범위에서 L1D 미스율에 가장 큰 영향을 준
변수는 블록 크기였다.

| 변경 요소 | Gzip 관측 결과             | MCF 관측 결과              | 종합 해석                         |
|:----------|:---------------------------|:---------------------------|:----------------------------------|
| 용량      | 8→32 KiB에서 0.36%p 감소   | 0.02%p 감소                | 용량 증가 효과가 제한적           |
| 블록 크기 | 16→64 B에서 11.40%p 감소   | 12.16%p 감소               | 가장 큰 개선 효과                 |
| 연관도    | 1→4 way에서 0.25%p 감소    | 0.16%p 감소                | 충돌 미스 감소 효과가 작게 관찰됨 |
| 교체 정책 | LRU가 FIFO보다 0.09%p 낮음 | LRU가 FIFO보다 0.03%p 낮음 | 정책별 차이가 작음                |

### 3.10.2 가장 낮은 미스율을 기록한 구성

| Benchmark | 기준 구성 미스율 | 최저 미스율 구성   | 최저 미스율 | 기준 대비 상대 감소율 |
|:----------|:----------------:|:-------------------|:-----------:|:---------------------:|
| Gzip      |      9.41%       | 64 B / 2-way / LRU |    5.62%    |         40.3%         |
| MCF       |      8.15%       | 64 B / 2-way / LRU |    4.10%    |         49.7%         |

두 벤치마크 모두 16 KiB 용량을 유지한 64 B 블록, 2-way, LRU 구성이 가장
낮은 L1D 미스율을 보였다. 이 구성은 실험한 후보 중에서 가장 좋은 결과를
기록했지만, 모든 프로그램과 캐시 환경에서 최적이라는 의미는 아니다.

### 3.10.3 두 벤치마크의 차이

기준 구성에서 Gzip의 L1D 미스율은 9.41%, MCF는 8.15%로 MCF가 낮았다.
하지만 L1D MPKI는 Gzip 49.17, MCF 61.52로 MCF가 더 높았다.

이는 미스율과 MPKI가 서로 다른 관점의 지표이기 때문이다. 미스율은 데이터
캐시 접근 횟수 중 미스가 차지하는 비율이고, MPKI는 명령어 1,000개당
발생한 미스 수이다. 따라서 데이터 접근 빈도가 높은 프로그램은 미스율이
낮더라도 명령어당 미스 횟수는 더 높을 수 있다.

이 결과는 캐시 성능을 평가할 때 단일 미스율만 사용하는 것보다 미스
횟수와 MPKI를 함께 고려하는 것이 유용함을 보여준다.

## 3.11 실험의 한계 및 추가 연구 방향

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
6.  **소스코드 수정:** 캐시 교체 알고리즘 자체를 수정하는 추가 실험은
    수행하지 않았다.

추가 연구에서는 L2D 용량과 연관도를 변경하고, Random 정책을 여러
시드에서 반복하며, `sim-outorder`를 활용해 타이밍 모델을 포함한 성능
비교를 수행할 수 있다. 또한 `cache.c`의 교체 정책을 직접 수정하여 기존
LRU/FIFO/Random과 새로운 정책을 비교하면 캐시 알고리즘 자체의 효과를 더
깊이 분석할 수 있다.

------------------------------------------------------------------------

# 4. 결론

본 프로젝트에서는 SimpleScalar 3.0의 `sim-cache`를 이용하여 Gzip과 MCF
프로그램의 L1 데이터 캐시 성능을 분석하였다. 캐시 용량, 블록 크기,
연관도, 교체 정책을 변경하면서 총 18회의 실험을 수행하였고, L1D 미스율과
MPKI, L2D 지역 미스율 및 writeback 통계를 비교하였다.

가장 큰 영향을 미친 요소는 블록 크기였다. 16 B에서 64 B로 블록 크기를
변경했을 때 두 벤치마크의 L1D 미스율이 크게 감소하였다. 이는 인접한
데이터 접근에서 공간적 지역성이 활용될 수 있음을 보여준다. 반면 캐시
용량과 연관도 변경은 상대적으로 작은 개선을 보였으며, 교체 정책 간
차이도 제한적이었다.

다만 64 B 블록 구성에서는 L2D 지역 미스율이 높아졌으므로, L1D
미스율만으로 전체 메모리 계층의 효율성을 판단하는 것은 적절하지 않다.
또한 `sim-cache`는 실제 실행 시간과 CPI를 제공하지 않으므로, 본 결과는
캐시 접근 통계에 근거한 비교로 해석해야 한다.

이번 실험을 통해 캐시의 용량뿐 아니라 블록 크기, 연관도, 교체 정책과
같은 설계 요소가 프로그램의 메모리 접근 특성과 함께 고려되어야 함을
확인하였다.

------------------------------------------------------------------------

# 부록 A. 실험 재현 명령어

아래 명령은 본 실험에서 사용한 설정을 재현하기 위한 것이다.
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

### Gzip 실험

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

### MCF 실험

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

### 결과 확인 명령

``` bash
grep '^sim_num_insn' ../results/gzip_base.txt

grep -E '^(dl1.miss_rate|dl1.misses|dl1.writebacks|dl2.miss_rate)' \
    ../results/gzip_base.txt

grep '^dl1.miss_rate' ../results/*.txt
```

------------------------------------------------------------------------

## 참고자료

1.  Computer Architecture, Fall 2026, *Performance Analysis of Cache
    Memory using SimpleScalar: Term Project Reference Manual*, pp. 2–24.
2.  Todd M. Austin, [SimpleScalar 3.0 Official
    Repository](https://github.com/toddmaustin/simplesim-3.0).
3.  [SimpleScalar
    `sim-cache.c`](https://github.com/toddmaustin/simplesim-3.0/blob/master/sim-cache.c).
4.  [SimpleScalar
    `cache.c`](https://github.com/toddmaustin/simplesim-3.0/blob/master/cache.c).
5.  [SimpleScalar
    `cache.h`](https://github.com/toddmaustin/simplesim-3.0/blob/master/cache.h).

------------------------------------------------------------------------

