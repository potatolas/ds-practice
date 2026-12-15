class MinStack {

    constructor(){
        this.stack = []
        this.minStack = []
    }

    push(num){
        const prevMin = this.minStack[this.minStack.length - 1] ?? Infinity
        const newMin = Math.min(prevMin, num)
        this.stack.push(num)
        this.minStack.push(newMin)
    }

    pop(num){
        this.minStack.pop()
        return this.stack.pop()
    }

    top(){
        return this.stack[this.stack.length - 1]
    }

    getMin(){
        return this.minStack[this.minStack.length - 1]
    }

}