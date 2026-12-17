const main = (temp) => {

    const ans = Array.from({ length: temp.length }, () => 0)
    const stack = []

    for(let i = 0; i < temp.length; i++){
        if(i === 0){
            stack.push({ t: temp[i], i: i })
            continue
        }
        while(stack.length > 0 && temp[i] > stack[stack.length - 1].t){
            const target = stack.pop()
            ans[target.i] = i - target.i
        }
        stack.push({ t: temp[i], i: i })
    }

    return ans
}


// dry run

[73,74,75,71,69,72,76,73]

i = 0, stack = [ { 73, 0 } ]
i = 1, ans = [1, ...] , stack = [ {74, 1} ]
i = 2, ans = [1, 1, ...], stack = [ { 75, 2 } ]
i = 3, stack [ { 75, 2 }, { 71, 3 } ]
[ { 75, 2 }, { 71, 3 }, 69-4 ]
[ { 75, 2 }, 72,5 ]
[ 76,6 ]
[ 76,6, 73,7 ]

