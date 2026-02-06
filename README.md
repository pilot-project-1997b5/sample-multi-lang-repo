# Sample Multi-Language Repository

이 repository는 C++와 Java를 함께 사용하는 복합 프로젝트 예제입니다.

## 🏗️ 프로젝트 구조

```
sample-multi-lang-repo/
├── .github/
│   └── workflows/
│       └── ci.yml              # CI workflow (병렬 빌드)
├── cpp-module/
│   ├── src/
│   │   └── calculator.cpp      # C++ 계산기
│   └── CMakeLists.txt
└── java-module/
    ├── src/
    │   └── main/
    │       └── java/
    │           └── com/example/
    │               └── Calculator.java  # Java 계산기
    └── pom.xml
```

## 🚀 빌드 방법

### C++ 모듈 빌드

```bash
cd cpp-module
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/bin/cpp_calculator
```

### Java 모듈 빌드

```bash
cd java-module
mvn clean package
java -jar target/java-module-1.0.0.jar
```

## 🔄 CI Workflow 특징

이 프로젝트의 CI는 **병렬 빌드**를 수행합니다:

1. **build-cpp job**: C++ 모듈 빌드 (병렬 실행)
2. **build-java job**: Java 모듈 빌드 (병렬 실행)
3. **combine-artifacts job**: 두 빌드 결과를 하나의 아티팩트로 결합

병렬 실행으로 빌드 시간을 최소화합니다!

## 🔄 Reusable Workflows 사용

복합 프로젝트에서 여러 compile workflow를 병렬로 사용:

```yaml
jobs:
  compile-cpp:
    uses: pilot-project-1997b5/yanmar-workflow/.github/workflows/compile-cpp.yml@main
    with:
      working-directory: cpp-module
      build-type: Release
  
  compile-java:
    uses: pilot-project-1997b5/yanmar-workflow/.github/workflows/compile-java.yml@main
    with:
      working-directory: java-module
      java-version: '17'
```

## 📝 실제 사용 사례

이런 구조는 다음과 같은 경우에 유용합니다:

- C++ 백엔드 + Java 프론트엔드
- C++ 네이티브 라이브러리 + Java 바인딩
- 마이크로서비스 모노레포 (각 서비스가 다른 언어)
