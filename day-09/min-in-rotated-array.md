const main = (nums) => {

    if(nums.length === 1){
        return nums[0]
    }

    let l = 0
    let r = nums.length - 1
    let mid = Math.floor((r + l) / 2)
    let min = Infinity

    while(l <= r){
        min = Math.min(min, nums[mid])

        if(nums[l] <= nums[mid] && nums[mid] <= nums[r]){
            r = mid - 1
        }
        else if(nums[l] <= nums[mid]){
            l = mid + 1
        }
        else if(nums[mid] <= nums[r]){
            r = mid - 1
        }

        mid = Math.floor((r + l) / 2)
    }

    return min
}