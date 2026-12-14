const main = (nums, k) => {

    // get initial sum
    let sum = 0
    for(let i = 0; i < k; i++){
        sum += nums[i]
    }

    let maxAvg = sum / k

    for(let i = 1; i <= nums.length - k; i++){
        sum = sum - nums[i - 1] + nums[i + k - 1]
        maxAvg = Math.max(maxAvg, sum / k)
    }

    return maxAvg
}