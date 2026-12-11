const twoSum = (arr, target) => {

    const idMap = new Map() // k = number value, v = index of number in arr

    for(let i = 0; i < arr.length; i++){

        const finding = target - arr[i]

        if(idMap.has(finding)){
            return [i, idMap.get(finding)]
        }

        idMap.set(arr[i], i)
    }

}