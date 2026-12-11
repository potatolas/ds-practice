const main = (s) => {

    const sanitize = (s) => {
        const aCode = "a".charCodeAt(0)
        const zCode = "z".charCodeAt(0)
        const ACode = "A".charCodeAt(0)
        const ZCode = "Z".charCodeAt(0)
        const zeroCode = "0".charCodeAt(0)
        const nineCode = "9".charCodeAt(0)
        const res = ''
        for(let c of s){
            const charCode = c.charCodeAt(0)
            if((aCode <= charCode && charCode <= zCode) || (ACode <= charCode && charCode <= ZCode) || (zeroCode <= charCode && charCode <= nineCode)){
                res += c.toLowerCase()
            }
        }
        return res
    }

    const newS = sanitize(s)

    let l = 0
    let r = newS.length - 1

    while(l <= r){
        if(newS[l] !== newS[r]){
            return false
        }

        l++; r--;
    }

    return true

}

// no sanitsation 

const main2 = (s) => {

    const aCode = "a".charCodeAt(0)
    const zCode = "z".charCodeAt(0)
    const ACode = "A".charCodeAt(0)
    const ZCode = "Z".charCodeAt(0)
    const zeroCode = "0".charCodeAt(0)
    const nineCode = "9".charCodeAt(0)

    const validChar = (c) => {
        const charCode = c.charCodeAt(0)
        return (aCode <= charCode && charCode <= zCode) || (ACode <= charCode && charCode <= ZCode) || (zeroCode <= charCode && charCode <= nineCode)
    }

    let l = 0
    let r = s.length - 1

    while(l < r){
        while (l < r && !validChar(s[l])) l++;
        while (l < r && !validChar(s[r])) r--;

        if (l >= r) return true;

        if(s[l].toLowerCase() !== s[r].toLowerCase()){
            return false
        }

        l++; r--;
    }

    return true

}