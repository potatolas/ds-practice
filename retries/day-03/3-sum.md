const main = (nums) => {


    const counts = new Map()

    for(let i = 0; i < nums.length; i++){
        const currCount = counts.get(nums[i]) || 0
        counts.set(nums[i], currCount + 1)
    }

    const uniqueNums = [...new Set(nums)]
    const indexMap = new Map()

    for(let i = 0; i < uniqueNums.length; i++){
        indexMap.set(uniqueNums[i], i)
    }

    const res = []

    for(let i = 0; i < uniqueNums.length; i++){
        for(let j = i; j < uniqueNums.length; j++){

            const finding = -(uniqueNums[i] + uniqueNums[j])

            if(indexMap.has(finding)){
                const k = indexMap.get(finding)

                if(i === j && j === k && counts.get(uniqueNums[i]) >= 3){
                    res.push([uniqueNums[i], uniqueNums[j], finding])
                }
                else if(i === j && j < k && counts.get(uniqueNums[i]) >= 2){
                    res.push([uniqueNums[i], uniqueNums[j], finding])
                }
                else if(i < j && j === k && counts.get(uniqueNums[j]) >= 2){
                    res.push([uniqueNums[i], uniqueNums[j], finding])
                }
                else if(i < j && j < k){
                    res.push([uniqueNums[i], uniqueNums[j], finding])
                }
            }

        }
    }

    return res
}