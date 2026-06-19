# Single-Number-III
from collections import Counter
nums=list(map(int,input("Enter numbers separated by space: ").split()))
count=Counter(nums)
r=[]
for i,c in count.items():
    if c==1:
        r.append(i)
print("Single numbers are:",r)
