# mysql
---
安装
---
- [x] sudo apt install libmysqlclient-dev



获取头文件目录和lib
---
- [ ] mysql_config --cflags --libs

SELECT * FROM yizhuang.HAD_20170920_OBJECT_GEO_LINE where ObjectID=%s order by SeqNum+0 asc;

简单代码
---
```C++
#include <mysql.h>
#include <iostream>
#include "mysqlHelper.h"
using namespace std;


int MysqlHelper::connectDB()
{
    m_con = new MYSQL();
    MYSQL * conn = (MYSQL *)m_con;
    mysql_init(conn);
    
    if(!mysql_real_connect(conn,"127.0.0.1","root","123456","mapdata",33060,NULL,CLIENT_FOUND_ROWS))
    {
        cout << "DB connect failed!" << endl;
        delete conn;
        m_con = NULL;
        return -1;
    }

    cout << "DB connect success!" << endl;

    return 0;
}

int MysqlHelper::closeDB()
{
    MYSQL * conn = (MYSQL *)m_con;

    if(conn)
    {
        cout << "DB close success!" << endl;
        mysql_close(conn);
        delete conn;
        m_con = NULL;
    }

    return 0;
}

MysqlHelper::MysqlHelper()
{
   
}
MysqlHelper::~MysqlHelper()
{
    closeDB();
}

int MysqlHelper::escapeString4K(const char* buf,int bufSize,char* outBuf,int cotBufSize)
{
    MYSQL * conn = (MYSQL *)m_con;
    if (m_con==NULL)
    {
        cout << "DB not connect" << endl;
        return -1;
    }

    unsigned long retn = mysql_real_escape_string(conn,outBuf,buf,bufSize);
    return retn;
}


int MysqlHelper::insertDB(const char* insertCmd)
{
    MYSQL * conn = (MYSQL *)m_con;
    if (m_con==NULL)
    {
        cout << "DB not connect" << endl;
        return -1;
    }

    int res;

    res=mysql_query(conn,insertCmd);

    if(res)
    {
        cout << "insertDB err:" << res <<endl;
        return -1;
    }else
    {
        cout << "insertDB ok" << endl;
    }
    

    return 0;

}



int mysqlTest()
{
    MysqlHelper sql;
    sql.connectDB();


    sql.insertDB("INSERT INTO `OBJS`(`type`, `objID`) VALUES (2, 99),(2, 88),(2, 77)");


    sql.closeDB();


    return 0;
}




int mysqlTest1()
{

    MYSQL conn;
    int res;
    MYSQL_RES *res_ptr; /*指向查询结果的指针*/
    MYSQL_FIELD *field; /*字段结构指针*/
    MYSQL_ROW result_row; /*按行返回的查询信息*/
    int row, column; /*查询返回的行数和列数*/
    int i, j; /*只是控制循环的两个变量*/

    mysql_init(&conn);
    if(mysql_real_connect(&conn,"127.0.0.1","root","123456","mapdata",33060,NULL,CLIENT_FOUND_ROWS)) //"root":数据库管理员 "":root密码 "test":数据库的名字
    {
        cout << "connect success!" << endl;
        res=mysql_query(&conn,"SELECT * FROM OBJS LIMIT 0,10;");
        if(res)
        {
            cout << "error" << endl;
        }
        else
        {
            cout << "ok" << endl;

            /*现在就代表执行成功了*/
            /*将查询的結果给res_ptr*/
            res_ptr = mysql_store_result(&conn);
            /*如果结果不为空，就把结果print*/
            if (res_ptr) 
            {
                /*取得結果的行数和*/
                column = mysql_num_fields(res_ptr);
                row = mysql_num_rows(res_ptr);
                //printf("查询到 %lu 行 \n", row);

                /*输出結果的字段名*/
                /*
                for (i = 0; field = mysql_fetch_field(res_ptr); i++)
                    printf("%s\t", field->name);
                printf("\n");
                */

                /*按行输出結果*/
                for (i = 0; i < row; i++)
                {
                    result_row = mysql_fetch_row(res_ptr);
                    for (j = 0; j < column; j++)
                    {
                        printf("%s\t", result_row[j]);
                    }
                    
                    printf("\n");  
                }  

            }  

            
        }
        mysql_close(&conn);
    }else
    {
        cout << "connect fail!" << endl;
    }
    
 

    return 0;
}

```