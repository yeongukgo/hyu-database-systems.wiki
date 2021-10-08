# Disk Space Manager (File Manager)

## Index

### [Others](#others-1)

1. [#define](##define)
2. [record 구조체](#2-record-구조체)
3. [entry 구조체](#3-entry-구조체)
4. [header_page_t 구조체](#4-header_page_t-구조체)
5. [page_t 구조체](#5-page_t-구조체)
6. [fd 변수](#6-fd-변수)

### [Utilities](#utilities-1)
1. [get_root_page_num](#get_root_page_num)
2. [get_num_of_pages](#get_num_of_pages)
3. [set_root_page_num](#set_root_page_num)
4. [offset_to_pagenum](#offset_to_pagenum)
5. [pagenum_to_offset](#pagenum_to_offset)

### [API (File manager API)](#api-file-manager-api-1)
1. [file_open](#file_open)
2. [file_alloc_page](#file_alloc_page)
3. [file_free_page](#file_free_page)
4. [file_read_page](#file_read_page)
5. [file_write_page](#file_write_page)

---
# Others

## 1. <a name="#define">#define</a>
```c
#define PAGE_SIZE 4096
#define HEADER_PAGE_RESERVED_SIZE 4072
#define FREE_PAGE_RESERVED_SIZE 4088
#define PAGE_HEADER_RESERVED_SIZE 104
#define HEADER_PAGE_NUM 0
#define RECORD_SIZE 128
#define ENTRY_SIZE 16
#define RECORD_VALUE_SIZE 120
#define LEAF_ORDER 32
#define INTERNAL_ORDER 249
```
* Disk space manager와 Index Manager에서 사용하기 위한 상수들을 선언한다.

---
## 2. <a name="record-구조체">record 구조체</a>
```c
typedef struct record { // 128 (8 + 120) Bytes.
    int64_t key;
    char value[RECORD_VALUE_SIZE];
} record;
```
* 8 Bytes 크기의 Key와 120 Bytes 크기의 Value를 member들로 갖는 record 구조체를 정의한다.
* 이는 [page_t 구조체](#5-page_t-구조체)가 leaf page로 사용될 때 member로 사용된다.

---
## 3. <a name="entry-구조체">entry 구조체</a>
```c
typedef struct entry { // 16 (8 + 8) Bytes.
    int64_t key;
    pagenum_t pagenum;
} entry;
```
* 8 Bytes 크기의 Key와 8 Bytes 크기의 Page number를 member들로 갖는 entry 구조체를 정의한다.
* 이는 [page_t 구조체](#5-page_t-구조체)가 internal page로 사용될 때 member로 사용된다.

---
## 4. <a name="header_page_t-구조체">header_page_t 구조체</a>
```c
// In-memory header page structure.
typedef struct header_page_t {
    pagenum_t free_page_num; // [0-7]
    pagenum_t root_page_num; // [8-15]
    uint64_t num_of_pages; // [16-23]
    char reserved[HEADER_PAGE_RESERVED_SIZE]; // [24-4095]
} header_page_t;
```
* 전체 크기가 4096 Bytes이며,  각각 8 Bytes 크기의 Free Page Number, Root Page Number, Number of pages를 member들로 갖는 header_page_t 구조체를 정의한다.
* Index Manager에서는 직접 사용하지 않고 Disk Space Manager에 구현된  별도의 getter/setter를 이용해 Header page에 접근한다.
* [file_read_page](#file_read_page), [file_write_page](#file_write_page) 함수에서 Header Page를 읽거나 수정하기 위해 사용할 때, page_t 구조체로 type casting하여 이용한다.

---
## 5. <a name="page_t-구조체">page_t 구조체</a>
```c
typedef struct page_t {
    // Page Header [0-127]
    pagenum_t parent_or_next_free_page_num; // [0-7]
    int32_t is_leaf; // [8-11]
    uint32_t num_of_keys; // [12-15]
    char reserved[PAGE_HEADER_RESERVED_SIZE]; // [16-119]
    pagenum_t right_sibling_or_one_more_page_num; // [120-127]

    union {
        record records[LEAF_ORDER - 1]; // [128-4095] (128 * 31 = 3968)
        entry entries[INTERNAL_ORDER - 1]; // [128-4095] (16 * 248 = 3968)
    } childs;
} page_t;
```
* 전체 크기가 4096 Bytes이며, Leaf / Internal / Free Page로 사용하기 위한 page_t 구조체를 정의한다.
* Leaf / Internal Page로 사용될 경우 Page Header에 해당하는 부분.
    * Leaf / Internal Page로 사용될 경우 Parent Page Number, Free Page로 사용될 경우 Next Free Page Number를 저장하기 위한 8 Bytes 크기의 parent_or_next_free_page_num을 member로 가진다.
    * Leaf / Internal Page로 사용될 경우 Is Leaf를 저장하기 위한 4 Bytes 크기의 is_leaf를 member로 가진다.
    * Leaf / Internal Page로 사용될 경우 Number of Keys를 저장하기 위한 4 Bytes 크기의 num_of_keys를 member로 가진다.
    * Page Header에서 아직 사용되지 않는 reserved 영역을 가진다.
    * Leaf Page로 사용될 경우 Right Sibling Page Number, Internal Page로 사용될 경우 One more page Number를 저장하기 위한 8 Bytes 크기의 right_sibling_or_one_more_page_num을 member로 가진다.
* Leaf / Internal Page로 사용될 경우 각각의 chlid를 저장하기 위한 공용체 childs를 가진다.
    * Leaf Page로 사용될 경우 31개의 [record](#2-record-구조체)를 저장하기 위한 배열 records를 공용체 childs의 member로 가진다.
    * Internal Page로 사용될 경우 248개의 [entry](#3-entry-구조체)를 저장하기 위한 배열 entries를 공용체 chlids의 member로 가진다.
* File manager API 함수들이 parameter로 받는 구조체이며, Index Manager에서도 이 구조체를 이용해 Page 단위로 data를 다룬다.

---
## 6. <a name="fd-변수">fd 변수</a>
```c
int fd; // File descriptor.
```
* File descriptor로 사용하기 위한 전역변수를 선언한다.
* 각 함수에서 open / pwrite / pread할 때 사용한다.
* 현재 1개의 table은 1개의 file에 저장되고, 휘발성의 unique table id가 허용되므로 이 값을 unique table id로 사용한다.

---
#  <a name="Utilities">Utilities</a>
과제 명세에서 구현을 권장한 API 외에, Index Manager 또는 현재 Disk Space Manager에서의 편의를 위해 만든 함수들. 

## 1. <a name="get_root_page_num">get_root_page_num</a>
```c
pagenum_t get_root_page_num()
```
* Header Page에서 Root Page Number를 읽어와서 `반환`한다.
* [header_page_t 구조체](#4-header_page_t-구조체)와 [file_read_page 함수](#file_read_page)를 사용한다.

---
## 2. <a name="get_num_of_pages">get_num_of_pages</a>
```c
uint64_t get_num_of_pages()
```
* Header Page에서 Number of Pages를 읽어와서 `반환`한다.
* [header_page_t 구조체](#4-header_page_t-구조체)와 [file_read_page 함수](#file_read_page)를 사용한다.

---
## 3. <a name="set_root_page_num">set_root_page_num</a>
```c
void set_root_page_num(pagenum_t pagenum)
```
* 추가/변경된 Root Page Number를 인자로 받아서 Header Page에 쓴다.
* [header_page_t 구조체](#4-header_page_t-구조체)와 [file_read_page 함수](#file_read_page), [file_write_page 함수](#file_write_page)를 사용한다.

---
## 4. <a name="offset_to_pagenum">offset_to_pagenum</a>
```c
pagenum_t offset_to_pagenum(__off_t offset)
```
* 인자로 받은 offset을 Page Number로 변환해서 `반환`한다.

---
## 5. <a name="pagenum_to_offset">pagenum_to_offset</a>
```c
off_t pagenum_to_offset(pagenum_t pagenum)
```
* 인자로 받은 Page Number를 offset으로 변환해서 `반환`한다.

---
# <a name="API">API (File manager API)</a>
과제 명세에서 구현하기를 강력하게 권장한 API 함수들.

## 1. <a name="file_open">file_open</a>
```c
int file_open(char* pathname)
```
1개 파일, 즉 1개 테이블을 open한다.
* 인자
    * pathname (char*) : 열고자 하는 file의 경로, 이름.
* 반환 : (int)
    * 열기 성공 시 해당 table의 unique table id.
    * 열기 실패 시 open 함수에서 반환된 error 값.

---
1. O_RDWR(read/write 가능), O_SYNC(kernel buffer를 사용하지 않고 disk에 바로 read/write) flags와 함께 file을 open한다. open 함수가 반환한 File descriptor 값을 전역변수 fd에 저장한다.
    * 성공 시, fd 값을 unique table id로 하여 `반환`한다.
2. 실패 시, O_RDWR, O_SYNC, O_CREAT flag와 함께 file을 새로 생성한다. 생성 시 액세스 권한은 0644로 한다.
    * open 함수가 반환한 File descriptor 값을 전역변수 fd에 저장한다.
    * 미리 생성해둔 [header_page_t 구조체](#4-header_page_t-구조체)를 memset 함수 등을 이용해서 초기화하고, [file_write_page 함수](#file_write_page)를 이용해 disk에 write한다.
3. fd 값을 `반환`한다. 위에서 성공했을 시 unique table id로 사용될 fd 값이 반환되며, 실패 시 error 값이 반환된다.

---
## 2. <a name="file_alloc_page">file_alloc_page</a>
```c
pagenum_t file_alloc_page()
```
현재 열려 있는 파일에 on-disk page를 allocate한다.
* 반환 : (pagenum)
    * 새로 할당된 page의 pagenum.

---
1. Header Page를 읽어서 Free Page가 존재하는지 확인한다.
    * 존재하지 않을 경우,
        * Header Page의 Number of Pages를 이용해 파일 끝에 새로운 Page를 할당하고 해당 pagenum을 저장한다.
        * Header Page의 Number of Pages 값을 1 증가시킨다.
    * 존재할 경우,
        * Header Page가 가리키고 있는 free page의 pagenum을 저장한다.
        * 해당 free page가 가리키는 next free page의 pagenum을 Header Page가 가리키게 한다.
2. 위에서 저장한 pagenum을 새로 할당한 pagenum으로 `반환`한다.

---
## 3. <a name="file_free_page">file_free_page</a>
```c
void file_free_page(pagenum_t pagenum)
```
현재 열려 있는 파일의 특정 on-disk page를 free한다.
* 인자
    * pagenum ([pagenum_t) : free하고자 하는 page의 pagenum.

---
1. 1개 page_t 구조체를 선언하고 memset 함수를 이용해 초기화한다.
2. 해당 구조체가 Header page가 가리키고 있던 free page를 next free page로 가리키게 하고, Header page는 인자로 받은 pagenum을 free page로 가리키게 한다.
3. 해당 구조체를 인자로 받은 pagenum에 write하고, header page 또한 변경사항대로 write한다.

---
## 4. <a name="file_read_page">file_read_page</a>
```c
void file_read_page(pagenum_t pagenum, page_t* dest)
```
현재 열려 있는 파일의 특정 on-disk page를 read한다.
* 인자
    * pagenum ([pagenum_t) : read하고자 하는 page의 pagenum.
    * dest (page_t*) : read한 page를 담고자 하는 page_t 구조체 포인터.

---
1. pread 함수를 이용해서 인자로 받은 pagenum을 가지는 page를, 인자로 받은 page_t 구조체 포인터에 담는다.

---
## 5. <a name="file_write_page">file_write_page</a>
```c
void file_write_page(pagenum_t pagenum, const page_t* src)
```
현재 열려 있는 파일의 특정 on-disk page에 추가/변경된 page 구조체를 write한다.
* 인자
    * pagenum ([pagenum_t) : write하고자 하는 page의 pagenum.
    * src (page_t*) : write하고자 하는 page를 담고 있는 page_t 구조체 포인터.

---
1. pwrite 함수를 이용해서 인자로 받은 page_t 구조체를, 인자로 받은 pagenum을 가지는 page에 write한다.
