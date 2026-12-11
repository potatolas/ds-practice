const main = (strs) => {

    const groups = new Map()

    const serialiseString = (s) => {
        const counts = Array.from({ length: 26 }, () => 0)
        const aCode = "a".charCodeAt(0)

        for(let c of s){
            const i = c.charCodeAt(0) - aCode
            counts[i]++
        }
        return counts.join("-")
    }

    for(let s of strs){
        const serialised = serialiseString(s)
        if(!groups.has(serialised)){
            groups.set(serialised, [s])
        }
        else{
            groups.get(serialised).push(s)
        }
    }

    return Array.from(groups.values())
}