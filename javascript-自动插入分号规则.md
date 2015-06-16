ECMAScript中行终结符
[ 
  \u000A, //换行
  \u000d, //回车
  \u2028, //换行
  \u2029  //分段
]
* 正则 \s会匹配空白字符集包含行终结符

###必须使用分号的语句，解析引擎会根据上下文自动插入分号。
    1、空语句
    
    2、变量声明语句
    var name;
    var age,name;
        
    3、[ break,continue,return,throw ] 
    
    4、do-while语句

###规则一
语句 [ continue,break,return,throw ] [ 行终结符 ] [ 表达式 ]
    
    function token(){
        var name = '小明';
        return //这里有换行符相当于 return ; 
        name;
    }

###规则二
[ 行终结符 ][ ++,-- ][ 表达式 ]
    [ 行终结符 ]
    ++( name = 0 ) //++ 前会自动插入

###规则三 for语句头部不会自动插入分号

    for( //因为for语句需要两个分号
    ){}

##规则四 if语句不会自动插入分号

    if( true ) //此处不会自动插入分号

* 参考 ECMAScript5