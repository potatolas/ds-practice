const main = (s) => {

    const stack = []
    const close = new Set([")", "}", "]"])

    for(let c of s){
        if(!close.has(c)){
            stack.push(c)
        }
        else {
            const target = stack.pop()
            if(target === '(' && c === ')'){
                continue
            }
            else if(target === '[' && c === ']'){
                continue
            }
            else if(target === '{' && c === '}'){
                continue
            }
            else {
                return false
            }
        }
    }

    if(stack.length > 0){ return false }

    return true
}