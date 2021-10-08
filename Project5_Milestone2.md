# transaction_manager
실제로 특정 계층에 속해 있는 것은 아니지만, 편의 상 index manager와 buffer manager 사이에 위치하도록 .h와 .cpp파일을 작성하였다. buffer manager에 접근할 일이 많고, 여기에서 작성한 함수를 index manager에서 접근할 일이 많기 때문에 그렇게 하였다.

## transaction_manager.h

### transaction 구조체
```c
enum trx_state {IDLE, RUNNING, WAITING};
typedef struct trx_t trx_t;
struct trx_t {
    int trx_id; // Trx id.
    enum trx_state state;

    list<lock_t*> acquired_locks;
    lock_t* acquiring_lock;
    list<lock_t*> wait_locks;

    pthread_mutex_t trx_latch;
    pthread_cond_t trx_cond;

    list<undo_log_t*> undo_log_list;
};
```
- 각각의 transaction에 관한 정보를 담기 위한 transaction 구조체이다.
- begin_trx 함수에 의해 할당/초기화되며 거기서 정해진 unique transaction id를 member로 가진다.
- Project 5 Supplement에서 제시된 바와 유사하나, 다른 점으로는
   - 현재 잡으려다가 conflict로 실패하고 잠들게 된 lock을 acquiring_lock이라는 lock*로 관리한다.
   - Exclusive lock은 여러 개의 Shared lock을 wait할 수 있으므로, lock_t*인 wait_lock 1개가 아니라, lock_t*의 list인 wait_locks를 member로 가진다.

 ### undo log 구조체
```c
struct undo_log_t {
    int table_id;
    pagenum_t pagenum;
    int64_t key;
    char old_value[SIZE_RECORD_VALUE];
};
```
- Project 5 Supplement에서 제시된 바와 유사하나, 다른 점으로는
   - pagenum을 추가하였다. abort로 인해 undo 실행 시, 해당하는 buffer page를 buffer에서 읽어와야 하는데, table_id와 key만 있을 시 index manager의 함수를 이용해서 해당하는 page를 탐색하는 소요가 생긴다. 따라서 pagenum을 undo log 구조체가 가지고 있도록 하였다.

### lock 구조체
```c
struct lock_t {
    int table_id;
    pagenum_t pagenum;
    int64_t key;

    trx_t* trx; // The trx has this lock.
    //list<trx_t*>* waiting_trxs; // The trxs are waiting for this lock.

    bool acquired;
    enum lock_mode mode;

    lock_t* prev;
    lock_t* next;
};
```
- Project 5 Supplement에서 제시된 바와 동일하다.

### lock hash bucket 구조체
```c
struct lock_hash_bkt_t {
    lock_t* head;
    lock_t* tail;
};
```
lock hash table에서 lock 구조체들의 linked list를 유지하기 위해 만들었다.

## transaction_manager.cpp

### 각각의 manager
- Project 5 Supplement에서는 lock_manager 및 transaction manager를 구조체로 제시했으나, 여기서는 각 table과 latch 등을 전역변수로 선언하여 사용했다.
- trx_table과 lock_table은 unorder_map을 사용하였다.

### trx_init_db
```c
int trx_init_db(int buf_num);
```
buf_init_db()를 호출하고, transaction table 등을 초기화를 수행한다.

### trx_shutdown_db
```c
int trx_shutdown_db(void);
```
buf_shutdown_db()를 호출하고, transaction table 등을 정리한다.


### trx_begin_trx
```c
int trx_begin_trx(void);
```
- Project 5 Supplement에서 제시된 바와 동일하다.

### trx_end_trx
```c
int trx_end_trx(int tid);
```
- Project 5 Supplement에서 제시된 바와 동일하다.

### for index manager
```c
void trx_acquire_trx_mgr_latch(void);
void trx_release_trx_mgr_latch(void);
trx_t* trx_get_trx(int trx_id);
```
- index manager에서 transaction manager의 latch / transaction들을 사용할 수 있도록 구현하였다.

### trx_acquire_record_lock
```c
int trx_acquire_record_lock(int table_id, pagenum_t pagenum, int64_t key, int trx_id, enum lock_mode mode);
```
- index manager의 find와 update 함수에서 record lock을 acquire하기 위해 구현하였다.
- Project 5 Supplement에서 제시된 바와 유사하다.

### trx_check_deadlock
```c
int trx_check_deadlock(int checking_trx_id, int cur_trx_id);
```
- trx_acquire_record_lock() 함수에서 deadlock checking을 하기 위해 구현하였다.
- exclusive가 shared 여러 개를 기다리는 상황 등을 고려하여 recursive하게 작성하였다.

### trx_abort_trx
```c
int trx_abort_trx(int tid);
```
- find/update 함수에서 trx_acquire_record_lock() 함수를 통해 deadlock을 발견하면 해당 trx를 abort하기 위해 작성하였다.
- Project 5 Supplement에서 제시된 바와 유사하다.

# buffer manager
Project 5 Supplement에서 제시된 바와 같이 buffer pool latch와 buffer page latch를 추가하고, 상위 layer에서 이를 사용할 수 있도록 함수를 작성하였다.

# index manager
Project 5 Supplement에서 제시된 바와 유사하게 find / update 함수를 구현하였다.