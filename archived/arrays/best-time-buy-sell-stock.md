const main = (prices) => {

    let max = 0
    let maxProfit = 0

    for(let i = prices.length - 1; i >= 0; i--){
        if(i === prices.length - 1){
            max = prices[i]
        }
        max = Math.max(prices[i], max)
        const currProfit = max - prices[i]
        maxProfit = Math.max(maxProfit, currProfit)
    }

    return maxProfit
}