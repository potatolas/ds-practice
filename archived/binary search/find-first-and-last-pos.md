const binarySearch = (arr, target) => {

	let l = 0; 
	let r = arr.length - 1;

    let first = -1
    let last = -1

    // find first
	while(l <= r){
        const mid = Math.floor((l + r) / 2)

        if(arr[mid] === target) {
            // check if its first
            if(arr[mid] !== arr[mid - 1]){ // arr[mid-1] may be undefined but still holds
                first = mid
                break;
            }
            else { // if mid !== first, its at left half
                r = mid - 1
            }

        }

        else if (arr[mid] < target){
            l = mid + 1
        }
        else if(arr[mid] > target){
            r = mid - 1
        }
    }

    l = 0; 
	r = arr.length - 1;

    // find last
	while(l <= r){
        const mid = Math.floor((l + r) / 2)

        if(arr[mid] === target) {
            // check if its last
            if(arr[mid] !== arr[mid + 1]){ // arr[mid + 1] may be undefined but still holds
                last = mid
                break;
            }
            else { // if mid !== last, its at right half
                l = mid + 1
            }
        }

        else if (arr[mid] < target){
            l = mid + 1
        }
        else if(arr[mid] > target){
            r = mid - 1
        }
    }

	return [first, last]
}
