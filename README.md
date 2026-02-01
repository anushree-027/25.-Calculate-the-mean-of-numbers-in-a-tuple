# 25.-Calculate-the-mean-of-numbers-in-a-tuple
tpl = eval(input("Enter Tuple: "))

length = len(tpl)
total = 0

for i in range(length):
    total = total + tpl[i]

mean = total / length

print("Given tuple is:", tpl)
print("The Mean of given tuple is:", mean)
