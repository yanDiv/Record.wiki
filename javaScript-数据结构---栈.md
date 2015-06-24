## 一、数组栈
    javascript数组已经足够强大，继承栈对象等功能。一下是利用原型继承数组实现的栈数据结构。其实本质上什么都没写

    function Stack(){
	}

	Stack.fn = Stack.prototype = [];

	Stack.fn.constructor = Stack;
	Stack.fn.peek = function(){
		return this[ this.length - 1 ];
	}
    var stack = new Stack();

    stack.push( 1 );