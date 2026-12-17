const main = (nums, target) => {

    let l = 0
    let r = nums.length - 1
    let mid = Math.floor((r+l)/2)

    while(l <= r){
        if(nums[mid] === target){
            return mid
        }
        else if (target < nums[mid]){
            r = mid - 1
        }
        else if (nums[mid] < target){
            l = mid + 1
        }

        mid = Math.floor((r+l)/2)
    }

    return -1
}