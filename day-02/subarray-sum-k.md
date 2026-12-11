const main = (nums, k) => {

    let count = 0

    for(let i = 0; i < nums.length; i++){
        let sum = 0
        for(let j = i; j < nums.length; j++){
            sum += nums[j]
            if(sum === k){
                count++;
            }
        }
    }

    return count;
}

// solution provided

const main = (nums, k) => {
    // Prefix sum → how many times we've seen it
    const frequencies = new Map([[0, 1]]);
    let sum = 0;
    let count = 0;

    for (const num of nums) {
        sum += num;

        // Find earlier prefixes we can subtract to leave k
        const toSubtract = sum - k;
        const matches = frequencies.get(toSubtract) ?? 0;
        count += matches;

        // Record the current prefix sum for future iterations
        const timesSeen = frequencies.get(sum) ?? 0;
        frequencies.set(sum, timesSeen + 1);
    }

    return count;
};