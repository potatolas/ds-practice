const main = (s) => {
    const zeroCode = "0".charCodeAt(0)
    const nineCode = "9".charCodeAt(0)

    const isNumber = (c) => {
        const charCode = c.charCodeAt(0)
        return zeroCode <= charCode && charCode <= nineCode
    }
    
    const stack = []

    let currentString = "";
    let currentNumber = 0;

    for (const char of s) {
        
        if(isNumber(char)){
            currentNumber = (currentNumber * 10) + Number(char)
        }
        else if(char === '['){
            stack.push({ s: currentString, n: currentNumber })

            currentString = ""
            currentNumber = 0
        }
        else if(char === ']'){
            const details = stack.pop()
            currentString = details.s + currentString.repeat(details.n)
        }
        else {
            currentString += char
        }
    }

    return currentString
}