const validParanthese = (s) => {
    const open = new Set(["(", "[", "{"])

    const stack = []

    for(let i = 0; i < s.length; i++){
        if(open.has(s[i])){
            stack.push(s[i])
        }
        else if(
            (stack.at(-1) === "(" && s[i] === ")") ||
            (stack.at(-1) === "{" && s[i] === "}") ||
            (stack.at(-1) === "[" && s[i] === "]") 
        ){
            stack.pop()
        }
        else {
            return false
        }
    }

    if(stack.length > 0){
        return false
    }

    return true   
}