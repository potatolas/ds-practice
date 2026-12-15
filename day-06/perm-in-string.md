const main = (s1, s2) => {

    const aCode = "a".charCodeAt(0)

    const getCharIndex = (c) => {
        return c.charCodeAt(0) - aCode
    }

    const serialise = (s) => {

        const arr = Array.from({ length: 26 }, () => 0)

        for(let c of s){
            arr[getCharIndex(c)] = (arr[getCharIndex(c)] || 0) + 1
        }

        return arr
    }


    const s1Serailised = serialise(s1)
    let currArr = serialise(s2.slice(0, s1.length))
    const check = () =>  s1Serailised.every((count, index) => count === currArr[index])
    let found = check()

    if(found) {
        return true
    }

    for(let i = 0; i <= s2.length - s1.length - 1; i++){
        
        currArr[getCharIndex(s2[i])]--;
        currArr[getCharIndex(s2[i + s1.length])]++;
        found = check()

        if(found){
            return true
        }
    }

    return false

}