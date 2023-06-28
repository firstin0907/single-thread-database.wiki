Welcome to the single-thread-database wiki!


## int64_t open_table (const char* pathname);
It is for opening a table file that named `pathname`. It actually calls the function of disk space manager layer, `int64_t file_open_table_file (const char* pathname)`, but it is provided for retaining layer structure principle.

## int db_insert (int64_t table_id, int64_t key, const char * value, uint16_t val_size);
It is for insert a record that has key and value into DBMS. It may operate when insert query given. This project use B+ tree structure in order to manage key index, so in this function, DBMS firstly find leaf node for given record to be inserted. Because slots of leaf node is ordered, it can be find a record easily. Then, the key, size and in-page offset of value is insert into that node. To retain slot order, we need more time to shift right slots to make space for new slot to be inserted. If there are no space to insert, DBMS allocate new page in disk, and split that node into two. By split data evenly into two pages, we can arrange new empty space.

## int db_find (int64_t table_id, int64_t key, char * ret_val, uint16_t * val_size);
It is for searching a record that has corresponding key. It may operate when point select query given. This function is also conducted by finding proper leaf node. Through that leaf node, DBMS can find a record or find what there are no record matching.

## int db_delete (int64_t table_id, int64_t key)
It is for deleting a record that has corresponding key. It may operate when delete given.
It find proper leaf node, delete that record. And if there are huge amount of space that can cause performance issue, then that node is merged and redistributed with its sibling according to the sum of the amount of free space of two node. As using B+ tree, merging operation can be done recursively.

## int db_scan (int64_t table_id, int64_t begin_key, int64_t end_key, std::vector<int64_t> * keys, std::vector<char*> * values, std::vector<uint16_t> * val_sizes)
It is for searching a record that has corresponding range of key. It may operate when range select query given. This function is also conducted by finding leaf node proper to be start position. Begining that leaf node, DBMS can find the set of records, with using sibling pointer of leaf node.

## int init_db();
It is for initialize DBMS, but I remained the definition of this function like `{ }`, if some initializing code is needed, this function can write that code here.

## init shutdown_db();
It is for shutdown DBMS. I called `void file_close_table_files()` here.