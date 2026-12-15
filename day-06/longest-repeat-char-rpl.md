const main = (s, k) => {
    const aCode = "A".charCodeAt(0)
    const getCharIndex = (c) => {
        return c.charCodeAt(0) - aCode
    }

    let l = 0
    let r = 0
    const currArr = Array.from({ length: 26 }, () => 0)
    let ans = 0

    while(r <= s.length - 1){
        currArr[getCharIndex(s[r])]++
        let length = r - l + 1
        let replacementsNeeded = length - Math.max(...currArr)

        if(replacementsNeeded <= k){
            ans = Math.max(length, ans)
        }
        else{
            while(replacementsNeeded > k && l <= r){
                currArr[getCharIndex(s[l])]--;
                l++
                length = r - l + 1
                replacementsNeeded = length - Math.max(...currArr)
            }
        }
    
        r++
    }

    return ans
}

// dry run

ABAB
A -> replacement needed = 0 -> ans = 1
AB -> replacement needed = 1 -> ans = 2
ABA -> replcement needed = 1 -> ans = 3
ABAB -> replacement neeede = 2 -> ans = 4

AABABBA
A -> rp = 0 -> ans 1
AA -> rp = 0 -> ans 2
AAB -> rp = 1 -> ans 3
AABA -> rp = 2 > 1 -> ABA -> rp = 1 -> ans 3
ABAB -> BAB -> ans 3
BABB -> ans 4
BABBA -> ABBA -> BBA ans 3

ans = 4

