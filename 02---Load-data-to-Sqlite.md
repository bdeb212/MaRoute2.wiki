## 1. prepare data in oracle.
## 2. export data to utf-8 text file using SqlDeveloper.
## 3. create tables in sqlite.
## 4. import data into sqlite db - ‘maroute.db’.
## 5. create an asserts folder in android project, put zipped sqllite db file into it.
## 6. initialize db when app is started first time 
https://github.com/jgilfelt/android-sqlite-asset-helper

### add dependencies
to build.gradle file, in 'app' level, not top-level.
    compile 'com.readystatesoftware.sqliteasset:sqliteassethelper:+'


