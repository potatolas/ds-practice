const main = (people, limit) => {
    const sortedPeople = people.sort((a, b) => a - b) // ascending
    let l = 0
    let r = sortedPeople.length - 1
    let boat = 0
    let soln = 0

    while(l <= r){

        if(boat === 0){
            boat += sortedPeople[r]
            r -= 1
        }
        else {
            if(boat + sortedPeople[l] <= limit){
                l += 1
            }

            soln += 1
            boat = 0 // reset boat
        }
    }

    if(boat !== 0){
        soln += 1
    }

    return soln
}

// dry run

people = [1, 2, 3], limit = 3

l = 0, r = 2, boat = 0, soln = 0 -> boat = 3, r = 1 -> soln = 1
l = 0, r = 1, boat = 0, soln = 1 -> boat = 2, r = 0 -> 2 + 1 <= 3 -> l = 1, soln = 2, boat = 0

l = 1, r = 0 -> no loop -> boat = 0 -> return 2