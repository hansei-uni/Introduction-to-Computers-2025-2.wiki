

### **1. 실습 목표**

본 실습은 임베디드 데이터베이스 엔진인 **SQLite**의 \*\*명령행 쉘(sqlite3.exe)\*\*을 활용하여, **데이터베이스와 테이블을 생성**하고 **데이터를 삽입 및 조회**하는 과정을 직접 수행함으로써 SQL과 데이터베이스의 기본 동작 원리를 이해하는 것을 목표로 합니다.

### **2. 실습 준비물**

  * 개인용 컴퓨터 (Windows 환경 권장)
  * SQLite 도구 모음 압축 파일 (`sqlite-tools-win32-x86-xxxxxxx.zip`)

-----

### **3. 실습 과정**

#### **3.1. SQLite 설치 및 실행**

1.  **다운로드:** SQLite 공식 홈페이지([[www.sqlite.org/download.html](https://www.sqlite.org/download.html)](https://www.sqlite.org/download.html))에 접속하여 **Windows용 Precompiled Binaries** 섹션에서 `sqlite-tools-win32-x86-xxxxxxx.zip` 파일을 다운로드합니다.
2.  **압축 해제:** 다운로드한 파일의 압축을 풉니다.
3.  **실행:** 압축 해제된 폴더 내의 **`sqlite3.exe`** 파일을 실행하여 명령어 쉘을 엽니다.
      * **확인:** `sqlite>` 프롬프트가 나타나면 정상적으로 실행된 것입니다.

#### **3.2. 임시 데이터베이스 연결 확인**

  * 실행 직후 화면에 `Connected to a transient in-memory database.` 메시지가 표시되는지 확인합니다. 이는 현재 작업이 메모리 상에서만 이루어지며, 저장하지 않으면 사라진다는 의미입니다.

#### **3.3. 테이블 생성 (CREATE)**

학과 정보를 저장할 **`department`** 테이블을 생성합니다. 다음 SQL 명령어를 입력하고 Enter를 누르세요.

```sql
CREATE TABLE department (
    departid INT NOT NULL,
    name VARCHAR(32) NOT NULL,
    numstudent INT NULL,
    PRIMARY KEY (departid)
);
```

  * **`departid`**: 학과 ID (정수, 필수 입력, 기본키)
  * **`name`**: 학과 이름 (문자열, 필수 입력)
  * **`numstudent`**: 학생 수 (정수, 선택 입력)

#### **3.4. 테이블 생성 확인**

  * 다음 명령어를 입력하여 테이블이 정상적으로 생성되었는지 확인합니다.
    ```bash
    .table
    ```
      * **결과:** `department`가 출력되어야 합니다.

#### **3.5. 데이터 삽입 (INSERT)**

생성된 `department` 테이블에 학과 정보를 입력합니다.

1.  **첫 번째 레코드 삽입:**
    ```sql
    INSERT INTO department VALUES (1, '컴퓨터정보공학과', 40);
    ```
2.  **데이터 확인:**
    ```sql
    SELECT * FROM department;
    ```
3.  **중복 키 오류 확인 (실습):**
      * 이미 존재하는 `departid`인 **1**을 사용하여 다시 입력을 시도해 봅니다.
    <!-- end list -->
    ```sql
    INSERT INTO department VALUES (1, '컴퓨터시스템공학과', 80);
    ```
      * **예상 결과:** `Error: UNIQUE constraint failed: department.departid` 오류 메시지가 출력되어야 합니다. (기본키 제약조건 확인)
4.  **추가 레코드 삽입:**
      * 오류를 확인한 후, 정상적인(중복되지 않는) ID로 데이터를 추가 입력합니다.
    <!-- end list -->
    ```sql
    INSERT INTO department VALUES (2, '컴퓨터시스템공학과', 80);
    INSERT INTO department VALUES (3, '컴퓨터정보통신공학과', 120);
    ```

#### **3.6. 전체 데이터 조회 (SELECT)**

  * 입력된 모든 데이터를 조회하여 확인합니다.
    ```sql
    SELECT * FROM department;
    ```
      * **결과 예시:**
        ```text
        1|컴퓨터정보공학과|40
        2|컴퓨터시스템공학과|80
        3|컴퓨터정보통신공학과|120
        ```

#### **3.7. 데이터베이스 파일 저장 및 불러오기**

1.  **파일로 저장:** 현재 메모리에 있는 데이터베이스를 파일로 저장합니다.
    ```bash
    .save univ
    ```
2.  **파일 불러오기:** 저장된 데이터베이스 파일을 다시 엽니다.
    ```bash
    .open univ
    ```
3.  **테이블 확인:** 불러온 데이터베이스에 테이블이 존재하는지 확인합니다.
    ```bash
    .tables
    ```

-----

### **4. 제출물**

1.  **실습 결과 스크린샷:**
      * `sqlite3.exe` 실행 화면
      * `CREATE TABLE` 실행 및 `.table` 확인 화면
      * `INSERT` 실행 및 `SELECT` 조회 결과 화면 (오류 메시지 포함)
      * `.save` 및 `.open` 실행 화면
2.  **실습 소감:** SQLite를 사용하여 SQL 명령어를 직접 실행해본 경험과 데이터베이스의 기본 동작 원리에 대한 이해를 간략히 서술하세요.