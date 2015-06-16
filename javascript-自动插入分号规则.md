##规则一
语句 [ continue,break,return,throw ] [ 行终结符 ] [ 表达式 ]
    
    function token(){
        var name = '小明';
        return //这里有换行符相当于 return ; 
        name;
    }

##规则二
[ 行终结符 ][ ++,-- ][ 表达式 ]

    ;++( name = 0 )
* 参考 ECMAScript5