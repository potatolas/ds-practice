const main = (nums, target) => {

    const seen = new Map()

    for(let i = 0; i < nums.length; i++){

        const finding = target - nums[i]

        if(seen.has(finding)){
            return [seen.get(finding), i]
        }

        seen.set(nums[i], i)
    }

    return [-1, -1] // fallback - should not be used
}