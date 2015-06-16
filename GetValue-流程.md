GetValue( v );

1、判断v是否为引用类型，不是则返回v。
2、设 that = GetBase( v ) 的返回值


    伪代码：
    var ret;
    if( !(( ret = Type( v )) == 'referrence') ){
        return ret;
    } 

    var that = GetBase( v );
    