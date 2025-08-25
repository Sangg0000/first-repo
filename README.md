def find_max(arr):
    if not arr:
        raise ValueError("List must not be empty.")
    m = arr[0]
    for x in arr[1:]:
        if x > m:
            m = x
    return m

def linear_search(arr, target):
    for i, x in enumerate(arr):
        if x == target:
            return i
    return -1

if __name__ == "__main__": 
    data = list(map(int, input("Enter space-separated integers: ").split()))
    print("Max:", find_max(data))
    t = int(input("Search for: "))
    idx = linear_search(data, t)
    print("index:" if idx != -1 else "Not found", idx if idx != -1 else "")

