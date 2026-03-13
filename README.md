import time

def linear_search_step_by_step(arr, target):
print(f"Searching for {target} in: {arr}")
for i in range(len(arr)):
print(f"Step {i+1}: Checking index {i} (Value: {arr[i]})")
time.sleep(0.5) # Simulated "one by one" delay
if arr[i] == target:
print(f" Match found at index {i}!")
return i
print("   No match, moving to next...")

print(" Element not found in the list.")
return -1

# Example
data = [10, 50, 30, 70, 80]
linear_search_step_by_step(data, 70)



 Output:
Searching for 70 in: [10, 50, 30, 70, 80]
Step 1: Checking index 0 (Value: 10)
No match, moving to next...
Step 2: Checking index 1 (Value: 50)
No match, moving to next...
Step 3: Checking index 2 (Value: 30)
No match, moving to next...
Step 4: Checking index 3 (Value: 70)
Match found at index 3!
