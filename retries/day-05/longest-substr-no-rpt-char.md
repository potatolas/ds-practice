const main = (s) => {

    if(s.length <= 1){
        return s.length
    }


    let l = 0
    let r = 1
    let ans = 1
    let chars = new Set([s[0]])

    while(r < s.length){

        while(chars.has(s[r])){
            chars.delete(s[l])
            l++;
        }

        chars.add(s[r])
        ans = Math.max(ans, r - l + 1)
        r++
    }

    return ans

}