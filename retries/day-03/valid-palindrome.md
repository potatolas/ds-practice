const main = (s) => {

    const aCode = "a".charCodeAt(0)
    const zCode = "z".charCodeAt(0)
    const zeroCode = "0".charCodeAt(0)
    const nineCode = "9".charCodeAt(0)

    const validChar = (c) => {
        const charCode = c.toLowerCase().charCodeAt(0)
        return (aCode <= charCode && charCode <= zCode || zeroCode <= charCode && charCode <= nineCode)
    }

    let l = 0
    let r = s.length - 1

    while(l <= r){
        while(s[l] && !validChar(s[l])){
            l++;
        }
        while(s[r] && !validChar(s[r])){
            r--;
        }

        if(l > r){
            break;
        }

        if(s[l].toLowerCase() === s[r].toLowerCase()){
            l++
            r--
        }
        else{
            return false
        }
    }

    return true

}