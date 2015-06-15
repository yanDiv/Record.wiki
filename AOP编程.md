## AOP编程
AOP - 切面编程，简单来说就是将一些事务和业务逻辑解耦，譬如日志输出，表单验证等都有应用常见。

### 示例

     var Person = {
         status: 'nothing',
         walk: function(){
             this.status = 'walking';
         },
         sleep: function(){
             this.status = 'sleeping'
         }
     }

     AOP.after( Person,'walk',function(){
         console.log( this.status );
     });

     AOP.after = function( object,type,fn ){
         return function(){
             object[ type ].apply( object,arguments );
             fn.apply( object,arguments )
         }
     }
