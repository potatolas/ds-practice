const main = (s) => {

    if(s.length <= 1){
        return s.length
    }

    let l = 0
    let r = 1 // TO BE CHECKED, YET TO ADD
    let chars = new Set([s[0]])
    let longest = 1

    while(r < s.length){
        while(chars.has(s[r])){
            chars.delete(s[l])
            l++
        }
        chars.add(s[r])
        longest = Math.max(longest, r - l + 1)
        r++
    }

    return longest
}

abcdefgd