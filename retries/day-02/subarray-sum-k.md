const main = (nums, k) => {

    const frequencies = new Map()
    let ans = 0
    let sum = 0

    for(let i = 0; i < nums.length; i++){

        sum += nums[i]
        const finding = sum - k // sum - finding = k

        if(sum === k){
            ans++;
        }

        if(frequencies.has(finding)){
            ans += frequencies.get(finding)
        }

        frequencies.set(sum, (frequencies.get(sum) || 0) + 1)
    }

    return ans

}

// some notes

imagine k = 4
and then [2, -2, 4]

the whole array -> +1 to ans // first if branch
[2, -2, 4] deduct [2, -2] -> +1 to ans // from freq