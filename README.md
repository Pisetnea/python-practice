# PRACTICE CODE

### REVERSE STRING


```python

tex = "Hello Baby"

reverseText = ""
for index inn range(1,len(text)+1):
    reverseText += text[-index]
print(reverseText)


```

#### result: ybaB olleH

### REVERSE STRINGE

```python

text = "Hello Baby"

lastIndex = len(text) - 1
reverseText = ""
for index in range(len(text)):
    reverseText += text[lastIndex-index]
print(reverseText)\


```

#### result: ybaB olleH

### ADD THE ODD NUMBER IN ARRAY TO THE NEW LIST

```python

arr = [5,7,8,4,3]
indexOfOdd = []
for i in range(len(arr)):
    if arr[i] % 2 == 1:
        indexOfOdd.append(i)
print(indexOfOdd)


```

#### Output: [0,1,4]

### FIND THE EVERAGE OF TOTAL NUMBER IN ARRAY

```python

arr = [5,7,8,4,3]
average = 0
sum = 0
for value in arr:
    sum += value # sum = sum + value
average = sum / len(arr)

print(average)


```

#### Output: 5.4

### FIND THE NEME IN ARR-OBJECT

```python

arr = [
    {'mame':'bopha','age':18},
    {'mame':'thida','age':12},
    {'mame':'kanha','age':16},
]

for dics in arr:
    print(dics['name'])

```

#### bopha
#### thida
#### kanha

### SUM NUMBER IN ARRAY

```python

arr =[5,7,8,4,3]
sum = 0
for value in arr:
    sum += value # sum = sum + value
print(sum)

```

#### Output: 27

### FIND THE EVEN NUMVER IN ARRAY

```python

arr = [5,7,8,4,3]

for value in arr:
    if value % 2 == 0:
        print(value)


``` 

#### Output: 8 4

### FIND THE MINIMUM NUMBER IN ARRAY

```python

arr = [10,40,20,4,3]

min = arr[0]
for value in arr:
    if value < min:
        min = value
print(min)


```

#### Output: 3

### REPLACE NUMBER ONE TO  ZERO AND THE NEX NUMBER IS NUMBER ONE

```python

arr = [0,0,1,0,0]

isFound = False
for i in range(len(arr) - 1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i+1] = 1
        isFound = True
print(arr)


```

#### Output: [0,0,0,1,0]

### REPLACE NUMBER NOE TO BACK INDEX

```python

arr = [0,0,1,0,0]

isFound = False
for i in range(len(arr) - 1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i-1] = 1
        isFound = True
print(arr)

```

#### Output: [0,1,0,0,0]

### FIND THE MAXIMAUN NUMBER IN ARRAY

```python

arr = [10,40,20,4,3]

max = arr[0]
for value in arr:
    if value > max:
        max = value
print(max)

```

#### Output: 40

## SUM arr2D 

```python

arr2D = [[1,2,3],
        [4,5,6],
        [7,8,9],
]
sum = 0
arr =[]
for row in range(len(arr2D)):
    for col in range(len(arr2D[row])):
        sum += arr2D[row][col]
    arr.append(sum)
    sum = 0
print(sum)

```





