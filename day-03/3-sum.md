const main = (nums) => {

    // sort first
    const sortedNums = nums.sort((a, b) => a - b)

    // first pass to computed indexes
    const countMap = new Map()
    for(let i = 0; i < sortedNums.length; i++){
        const count = countMap.get(sortedNums[i]) || 0
        countMap.set(sortedNums[i], count + 1)
    }

    // de-dupe
    const processedNums = [...new Set(sortedNums)]

    // loops
    const res = []
    for(let i = 0; i < processedNums.length; i++){
        for(let j = i; j < processedNums.length; j++){
            const finding = -(processedNums[i] + processedNums[j])
            if(countMap.has(finding)){
                if(processedNums[i] === processedNums[j] && processedNums[i] === finding && countMap.get(finding) >= 3){
                    res.push([processedNums[i], processedNums[j], finding])
                }
                else if(processedNums[i] === processedNums[j] && countMap.get(processedNums[i]) >= 2 && finding > processedNums[j]){
                    res.push([processedNums[i], processedNums[j], finding])
                }
                else if(processedNums[i] < processedNums[j] && processedNums[j] === finding && countMap.get(processedNums[j]) >= 2){
                    res.push([processedNums[i], processedNums[j], finding])
                }
                else if(processedNums[i] < processedNums[j] && processedNums[j] < finding) {
                    res.push([processedNums[i], processedNums[j], finding])
                }
            }
        }
    }

    return res
}

const mainNoSort = (nums) => {
    // first pass to computed indexes
    const countMap = new Map()
    for(let i = 0; i < nums.length; i++){
        const count = countMap.get(nums[i]) || 0
        countMap.set(nums[i], count + 1)
    }

    // de-dupe
    const processedNums = [...new Set(nums)]
    let indexMap = new Map()

    for(let i = 0; i < processedNums.length; i++){
        indexMap.set(processedNums[i], i)
    }

    // loops
    const res = []
    for(let i = 0; i < processedNums.length; i++){
        for(let j = i; j < processedNums.length; j++){
            const finding = -(processedNums[i] + processedNums[j])
            if(countMap.has(finding)){
                const k = indexMap.get(finding)
                if(i === j && j === k && countMap.get(finding) >= 3){ // a,a,a
                    res.push([processedNums[i], processedNums[j], finding])
                }
                else if(i === j && j < k && countMap.get(processedNums[i]) >= 2){ // a,a,b
                    res.push([processedNums[i], processedNums[j], finding])
                }
                else if(i < j && j === k && countMap.get(processedNums[j]) >= 2){ // a,b,b
                    res.push([processedNums[i], processedNums[j], finding])
                }
                else if(i < j && j < k) { // a,b,c
                    res.push([processedNums[i], processedNums[j], finding])
                }
            }
        }
    }

    return res
}