const main = (height) => {

    let l = 0
    let r = height.length - 1
    let maxWater = 0

    while(l < r) {
        const currWater = (r - l) * Math.min(height[l], height[r])
        maxWater = Math.max(maxWater, currWater)

        if(height[l] < height[r]){
            l = l + 1
        }
        else {
            r = r - 1
        }
    }

    return maxWater

}