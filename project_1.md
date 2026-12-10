# SimpleScalar를 활용한 캐시 메모리 성능 분석

**Computer Architecture · 2026학년도 2학기 Term Project**  
**팀 구성:** 1인 1조  
**학번:** [입력]  
**이름:** [입력]

> 작성용 초안: 대괄호로 표시한 부분은 본인의 실행 결과와 캡처로 교체한다. 아직 수행하지 않은 실험이나 소스 변경을 완료했다고 기재하지 않는다. 아래 구성은 교안 23~24페이지의 세 가지 필수 제출 항목에 대응한다.

---

# 1. SimpleScalar 사용법 및 소스코드에 대한 세미나 결과서

## 1.1 실습 목적

본 프로젝트에서는 SimpleScalar의 `sim-cache` 시뮬레이터를 사용하여 캐시 구성 요소가 메모리 접근 성능에 미치는 영향을 분석한다. L1 데이터 캐시의 용량, 블록 크기, 연관도 및 교체 정책을 독립적으로 변경하고, 동일한 입력에 대한 gzip과 mcf의 캐시 미스율 및 명령어당 미스 횟수를 비교한다. 결과를 시간적·공간적 지역성, 용량 미스 및 충돌 미스와 관련지어 해석한다.

## 1.2 SimpleScalar의 개요와 시뮬레이터 종류

SimpleScalar는 명령어 집합과 마이크로아키텍처를 소프트웨어로 모델링하여 프로그램 실행 및 구조적 성능을 분석할 수 있는 도구이다. 교안 12~13페이지에서 본 과제에 사용하는 도구로 Sim-Cache를 제시한다.

| 시뮬레이터 | 기능 |
|---|---|
| sim-fast | 타이밍을 상세하게 모델링하지 않는 빠른 기능적 실행 |
| sim-safe | 명령어 실행과 접근 오류 검사 |
| sim-profile | 실행 명령어 및 프로그램 특성 통계 수집 |
| sim-cache | L1/L2 캐시와 TLB 접근 통계 수집 |
| sim-bpred | 분기 예측 통계 수집 |
| sim-outorder | 비순차 실행 및 파이프라인 등을 반영한 성능 시뮬레이션 |

Sim-Cache는 기능적 캐시 시뮬레이터이므로 결과의 `sim_elapsed_time`은 시뮬레이터 자체의 실행 시간이다. 대상 CPU의 실행 시간이나 CPI로 해석하지 않는다.

## 1.3 Sim-Cache 사용 방법

교안 18~21페이지의 명령어 형식은 다음과 같다.

```bash
./sim-cache -redir:sim [결과파일] -max:inst [최대명령어수] [캐시옵션] [프로그램경로] [프로그램인자]
```

| 옵션 | 의미 |
|---|---|
| `-redir:sim` | 시뮬레이터의 설정 및 통계를 파일로 저장 |
| `-redir:prog` | 벤치마크 프로그램 출력을 별도 파일에 저장 |
| `-max:inst` | 최대 실행 명령어 개수 지정 |
| `-seed` | 난수 시드 설정 |
| `-cache:il1`, `-cache:il2` | L1/L2 명령어 캐시 설정 |
| `-cache:dl1`, `-cache:dl2` | L1/L2 데이터 캐시 설정 |

캐시 설정 형식은 `name:nsets:bsize:assoc:repl`이다. 예를 들어 `-cache:dl1 dl1:256:32:2:l`은 256개 세트, 32바이트 블록, 2-way, LRU의 데이터 캐시를 설정한다. 데이터 용량은 256 × 32 × 2 = 16,384 B = 16 KiB이다. 교체 정책은 `l`(LRU), `f`(FIFO), `r`(Random)이다.

## 1.4 소스코드 분석

다음은 공개 SimpleScalar 3.0 소스를 참고한 구조 분석이다. LMS 배포본의 세부 내용은 아래 명령으로 확인하고, 해당 부분의 캡처와 설명을 추가한다.

| 소스 파일 | 역할 |
|---|---|
| `main.c` | 공통 실행 초기화 및 시뮬레이터 제어 |
| `sim-cache.c` | 캐시 옵션 등록, 캐시 초기화, 명령어 실행에 따른 캐시 접근 및 통계 등록 |
| `cache.c` | 캐시 생성, 태그 검색, hit/miss 처리, 블록 교체, writeback 처리 |
| `cache.h` | 캐시 구조체, 교체 정책 및 관련 함수 선언 |

```bash
cd ~/simplescalar/simplesim-3.0
grep -nE 'sim_reg_options|sim_check_options|sim_reg_stats|cache_access|cache_create' sim-cache.c
grep -nE 'cache_access|cache_create|cache_reg_stats|case LRU|case FIFO|case Random' cache.c
```

`sim-cache.c`의 옵션 처리 과정에서 각 레벨 캐시의 구성이 결정된다. 프로그램 실행 중 명령어 인출과 데이터 참조가 발생하면 `cache_access()` 등을 통해 캐시 상태가 갱신된다. `cache.c`에서는 주소에 대응하는 세트 및 태그를 검색하고, 유효 블록과 태그가 일치하면 hit로 처리한다. Miss 발생 시 블록을 채우며 필요하면 교체 정책에 따라 희생 블록을 선택한다. 수정된 블록을 교체하는 경우에는 writeback이 발생할 수 있다. 통계는 `cache_reg_stats()` 등을 통해 등록된다.

| 정책 | 동작 및 예상 특성 |
|---|---|
| LRU | 최근 참조 이력을 이용하여 오래 사용되지 않은 블록을 교체한다. 시간적 지역성이 높은 접근에서 유리할 수 있다. |
| FIFO | 가장 먼저 삽입된 블록을 교체한다. 이후 참조 빈도를 직접 반영하지 않는다. |
| Random | 후보 블록 중 하나를 난수로 선택한다. 난수 시드에 따라 결과가 달라질 수 있다. |

[그림 1 삽입: sim-cache.c의 옵션 등록 또는 캐시 접근 함수]

[그림 2 삽입: cache.c의 교체 정책 처리 부분]

---

# 2. SimpleScalar 설치 및 실행 과정에 대한 설명

## 2.1 실습 환경

| 항목 | 구성 |
|---|---|
| Host OS | Windows |
| 가상화 프로그램 | VMware Workstation Pro 26H1 계열 |
| Guest OS | Ubuntu 22.04.5 LTS (64-bit) |
| 시뮬레이터 | SimpleScalar 3.0, Alpha target |
| 설치 위치 | `/home/geunwong/simplescalar` |
| RAM / vCPU | [VMware 설정에서 확인 후 입력] |

[그림 3 삽입: VMware의 Ubuntu 실행 화면]

## 2.2 패키지 설치

Ubuntu 터미널에서 패키지 목록을 갱신한 후 원격 접속, 편집기 및 소스 빌드에 필요한 패키지를 설치한다. 교안 3~4페이지의 명령을 사용하였다.

```bash
sudo apt update
sudo apt install vim ssh
sudo apt install -y bison flex gzip gcc-multilib libz1 libncurses5 libbz2-1.0 make
```

[그림 4 삽입: 패키지 설치 또는 버전 확인 결과]

## 2.3 SimpleScalar 설치 파일 및 환경 변수

LMS의 `2. simplescalar.zip`에서 `simplesim-3v0e.tgz`와 `simpleutils-2.0d.tar.gz`를 추출하여 홈 디렉터리의 `simplescalar` 폴더에 배치한다. `.bashrc`에 다음 설정을 추가한다.

```bash
HOST=i386-pc-linux
IDIR=/home/geunwong/simplescalar
TARGET=sslittle-na-sstrix
```

```bash
source ~/.bashrc
echo $HOST $IDIR $TARGET
```

[그림 5 삽입: 환경 변수 확인 결과]

## 2.4 simpleutils 및 simplesim 컴파일

교안 7~10페이지에 따라 다음 과정으로 설치한다. 이미 설치한 경우 명령을 다시 실행할 필요는 없다.

```bash
cd "$IDIR"
tar xf simplesim-3v0e.tgz
tar xf simpleutils-2.0d.tar.gz
cd binutils-2.5.2
./configure --host=$HOST --target=$TARGET --with-gnu-as --with-gnu-ld --prefix=$IDIR
make all
make install
cd "$IDIR/simplesim-3.0"
make config-alpha
make
```

설치 검증 명령은 다음과 같다.

```bash
./sim-safe tests/bin/test-math
```

[그림 6 삽입: sim-safe 정상 실행 및 통계 출력 화면]

## 2.5 Benchmark 설치 및 실행

LMS에서 제공된 `3. benchmark.tar`를 `$IDIR`에 복사하고 압축을 해제한다. 본 실험에서는 gzip과 mcf를 사용한다.

```bash
cd "$IDIR"
# benchmark.tar가 이미 설치되어 있다면 아래 압축 해제 작업은 생략
# tar xf benchmark.tar
ls benchmark/gzip benchmark/mcf
cd simplesim-3.0
```

| Benchmark | 분류 | 용도 | 실행 파일 | 입력 파일 |
|---|---|---|---|---|
| gzip | Integer | 데이터 압축 | gzip00.peak.ev6 | input.combined |
| mcf | Integer | 조합 최적화 | mcf00.peak.ev6 | inp.in |

Gzip의 인자 `60`은 입력 파일 뒤에 별도로 전달한다. 각 실행의 캐시 통계는 `-redir:sim`을 이용해 독립된 파일에 저장한다.

[그림 7 삽입: benchmark 폴더 및 sim-cache 기준 실행 확인]

---

# 3. SimpleScalar 실습 결과 제시 및 결과 분석

## 3.1 실험 목적 및 가설

캐시 구성 요소의 독립적인 효과를 확인하기 위해 공통 기준 모델을 선정하고, 한 실험에서는 하나의 관심 변수만 변경한다. 블록 크기와 연관도를 변경하는 경우에는 세트 수를 조정하여 전체 데이터 캐시 용량이 일정하도록 통제한다.

- 용량 증가: 작업 집합이 캐시에 더 많이 수용되면 용량 미스가 감소할 수 있다.
- 블록 크기 증가: 공간적 지역성 활용이 증가할 수 있지만 저장 가능한 블록 수가 감소한다.
- 연관도 증가: 동일 세트에 매핑된 블록을 함께 보관하여 충돌 미스를 줄일 수 있다.
- 교체 정책 변경: 참조 패턴과 교체 정책의 적합성에 따라 미스율이 달라질 수 있다.

위 항목은 실험 전 가설이며, 실제 관측 결과와 구별한다.

## 3.2 통제 조건 및 실험 구성

| 항목 | 설정 |
|---|---|
| Simulator | sim-cache (Alpha) |
| 최대 실행 명령어 수 | 1,000,000,000 (변경 시 실제 값으로 수정) |
| 난수 시드 | 1 |
| L1 Instruction | 128 sets × 64 B × 1 way = 8 KiB, LRU |
| L2 Instruction | 128 sets × 64 B × 4 ways = 32 KiB, LRU |
| L2 Data | 1024 sets × 64 B × 2 ways = 128 KiB, LRU |
| L1 Data baseline | 256 sets × 32 B × 2 ways = 16 KiB, LRU |
| Benchmark | gzip, mcf |

| 실험 ID | 변경 요소 | Sets | Block (B) | Way | 용량 (KiB) | 정책 |
|---|---|---:|---:|---:|---:|---|
| base | 기준 | 256 | 32 | 2 | 16 | LRU |
| size8 | 용량 | 128 | 32 | 2 | 8 | LRU |
| size32 | 용량 | 512 | 32 | 2 | 32 | LRU |
| block16 | 블록 | 512 | 16 | 2 | 16 | LRU |
| block64 | 블록 | 128 | 64 | 2 | 16 | LRU |
| way1 | 연관도 | 512 | 32 | 1 | 16 | LRU |
| way4 | 연관도 | 128 | 32 | 4 | 16 | LRU |
| fifo | 교체 정책 | 256 | 32 | 2 | 16 | FIFO |
| random | 교체 정책 | 256 | 32 | 2 | 16 | Random |

총 9가지 구성 × 2개 벤치마크 = 18회로 설계하였다. 기준 조건은 중복 실행하지 않고 각 비교 실험에 공통으로 활용한다. 동일 벤치마크에 대해 실제 실행 명령어 수가 동일한지 확인한 후 결과를 비교한다.

## 3.3 실험 명령어와 평가 지표

기준 모델 실행 예시(gzip):

```bash
cd ~/simplescalar/simplesim-3.0
mkdir -p ../results/1000000000
./sim-cache -seed 1 -max:inst 1000000000 \
  -redir:sim ../results/1000000000/gzip_base.txt \
  -cache:il1 il1:128:64:1:l -cache:il2 il2:128:64:4:l \
  -cache:dl2 dl2:1024:64:2:l -cache:dl1 dl1:256:32:2:l \
  ../benchmark/gzip/gzip00.peak.ev6 ../benchmark/gzip/input.combined 60
```

전체 실험은 별도의 `run_cache.sh`를 이용해 동일한 설정 규칙으로 수행한다. `analyze_cache.py`로 원본 로그를 파싱하여 `summary.csv`, `tables.md` 및 그래프를 생성한다.

- L1D Miss Rate (%) = L1D Misses / L1D Accesses × 100
- L1D Hit Rate (%) = 100 − L1D Miss Rate (%)
- MPKI = Cache Misses / Executed Instructions × 1000
- L2D Local Miss Rate (%) = L2D Misses / L2D Accesses × 100

L2 local miss rate는 L2에 실제 접근한 요청에 대한 미스율이므로 L1 미스율과 분모가 다르다. L2에 대한 부담은 L2 접근 횟수, L2 misses 및 L2 MPKI를 함께 고려한다. Writeback에 대해서는 별도의 횟수를 확인한다.

## 3.4 실험 1: 캐시 용량 변화

| 용량 (KiB) | gzip L1D Miss Rate (%) | mcf L1D Miss Rate (%) | gzip MPKI | mcf MPKI |
|---:|---:|---:|---:|---:|
| 8 | [측정] | [측정] | [측정] | [측정] |
| 16 | [측정] | [측정] | [측정] | [측정] |
| 32 | [측정] | [측정] | [측정] | [측정] |

![그림 8. 캐시 용량에 따른 L1D 미스율](results/1000000000/figures/capacity.png)

**결과 및 분석:** [8→16 KiB, 16→32 KiB의 미스율 변화량을 각각 비교한다. 개선 폭이 감소하는지 확인하고, working set과 시간적 지역성에 관련지어 가능한 원인을 제시한다. 용량 변경은 세트 수도 바꾸므로 미스율 변화 전체를 순수한 capacity miss로 단정하지 않는다.]

## 3.5 실험 2: 블록 크기 변화

| Block (B) | gzip L1D Miss Rate (%) | mcf L1D Miss Rate (%) | gzip MPKI | mcf MPKI |
|---:|---:|---:|---:|---:|
| 16 | [측정] | [측정] | [측정] | [측정] |
| 32 | [측정] | [측정] | [측정] | [측정] |
| 64 | [측정] | [측정] | [측정] | [측정] |

![그림 9. 블록 크기에 따른 L1D 미스율](results/1000000000/figures/block.png)

**결과 및 분석:** [공간적 지역성의 이점과 블록 수 감소(1024→512→256개)의 상충 관계를 실제 결과로 설명한다. 미스율이 감소하더라도 메모리 전송량과 미스 페널티까지 감소했다고 단정하지 않는다.]

## 3.6 실험 3: 연관도 변화

| Way | gzip L1D Miss Rate (%) | mcf L1D Miss Rate (%) | gzip MPKI | mcf MPKI |
|---:|---:|---:|---:|---:|
| 1 | [측정] | [측정] | [측정] | [측정] |
| 2 | [측정] | [측정] | [측정] | [측정] |
| 4 | [측정] | [측정] | [측정] | [측정] |

![그림 10. 연관도에 따른 L1D 미스율](results/1000000000/figures/ways.png)

**결과 및 분석:** [동일 용량에서 direct-mapped와 set-associative의 미스율 차이를 비교한다. Set 매핑 충돌이 줄어들 가능성과 연관도 증가에 따른 비교 회로 및 접근 지연의 트레이드오프를 설명한다. 본 시뮬레이터는 해당 접근 지연을 측정하지 않는다.]

## 3.7 실험 4: 교체 정책 변화

| 교체 정책 | gzip L1D Miss Rate (%) | mcf L1D Miss Rate (%) | gzip MPKI | mcf MPKI |
|---|---:|---:|---:|---:|
| LRU | [측정] | [측정] | [측정] | [측정] |
| FIFO | [측정] | [측정] | [측정] | [측정] |
| Random | [측정] | [측정] | [측정] | [측정] |

![그림 11. 교체 정책에 따른 L1D 미스율](results/1000000000/figures/policy.png)

**결과 및 분석:** [각 벤치마크의 가장 낮은 미스율을 기록한 정책을 제시한다. 시간적 지역성 또는 순환 참조에 관련지어 설명하고, Random은 시드 1에서 관찰한 단일 결과임을 명시한다.]

## 3.8 L1과 L2의 상호 영향 및 종합 분석

![그림 12. 설정별 L2D MPKI](results/1000000000/figures/l2_mpki.png)

[자동 생성된 tables.md의 L2 및 추가 통계 표를 여기에 삽입한다.]

| Benchmark | 가장 낮은 L1D 미스율 구성 | 기준 미스율 (%) | 최저 미스율 (%) | 상대 감소율 (%) |
|---|---|---:|---:|---:|
| gzip | [측정] | [측정] | [측정] | [계산] |
| mcf | [측정] | [측정] | [측정] | [계산] |

상대 감소율 = (기준 미스율 − 변경 미스율) / 기준 미스율 × 100. 기준 미스율이 0이면 상대 감소율은 정의되지 않는다. 미스율의 절대 차이는 퍼센트포인트(pp)로 구분한다.

[두 벤치마크의 메모리 접근 특성이 어떻게 다를 가능성이 있는지, 실제 미스율과 MPKI 및 writeback을 근거로 비교한다. 프로그램 특성만으로 지역성이나 미스 종류를 확정하지 않는다. L1D 미스 감소가 L2D MPKI에도 반영되었는지 설명한다.]

## 3.9 추가 실험: 소스코드 수정 (선택)

[실제로 수행했을 때만 포함한다. 예: MRU 교체 정책을 별도로 구현하고, 원본 및 수정 코드·컴파일 과정·비교 결과·동작 검증을 제시한다. 수행하지 않았다면 이 절을 삭제한다. 기존 LRU/FIFO/Random 옵션 선택은 소스 수정 가점 실험에 해당하지 않는다.]

## 3.10 결론 및 한계

[측정 결과에 따라 가장 영향이 컸던 변수와 벤치마크별 차이를 수치로 요약한다. 실험한 9가지 후보 중 미스율 또는 MPKI가 가장 낮은 구성을 제시한다. 모든 캐시 설계에 대한 전역 최적해라고 주장하지 않는다.]

본 실험의 한계는 기능적 캐시 시뮬레이션에 기반한다는 점이다. 캐시 접근 지연, 미스 페널티, 실제 실행 사이클, 하드웨어 비용은 직접 측정하지 않는다. 제한된 벤치마크와 명령어 구간, 난수 시드에 대한 결과이므로 전체 프로그램 또는 다른 작업 부하로 일반화하는 데 주의해야 한다. 또한 집계된 miss 통계만으로 compulsory, capacity, conflict miss를 정확하게 분해할 수 없다.

---

## 참고자료

1. Computer Architecture, Fall 2026, *Performance Analysis of Cache Memory using SimpleScalar: Term Project Reference Manual*, pp. 2–24.
2. Todd M. Austin, SimpleScalar 3.0 공개 소스: https://github.com/toddmaustin/simplesim-3.0
3. SimpleScalar Tool Set, LaCASA, University of Alabama in Huntsville: https://lacasa.uah.edu/index.php/tools-tutorials/simplescalar-tool-set
