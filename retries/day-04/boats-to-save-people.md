const main = (people, limit) => {

    people.sort((a,b) => a - b) // sorted ascending

    let boats = 0

    let l = 0
    let r = people.length - 1

    while(l <= r){
        if(r === l){
            boats++
            break;
        }

        if(people[r] + people[l] <= limit){
            l++
        }
        r--
        boats++
    }

    return boats

}