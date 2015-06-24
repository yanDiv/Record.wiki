## 单向链表
    var undefined = void 0;

	function Node( data ){
		this.data = data || undefined;
	}

	Node.prototype = {
		constructor: Node,
		next: function( node ){
			if( !node ){
				return  this._next;
			}

			this._next = node;
		}
	}

    Link.prototype = {
		constructor: Link,
		append: function( data ){
			var holder,
				node;

			if( data ){
				node = new Node( data );

				if( this.root ){
					holder = this.tail();
					holder.next( node );
				} else {
					holder = this.root = node;
				}
			}

			return this;
		},
		tail: function(){
			var holder = this.root;

			while( holder._next ){
				holder = holder.next()
			}

			return holder;
		},
		print: function(){
			var holder = this.root;

			while( holder ){
				console.log( holder.data );
				holder = holder.next();
			}

			return this;
		}
	}

	var link = new Link();

	link.append( 1 )
		.append( 2 )
		.append( 3 )
		.print()
