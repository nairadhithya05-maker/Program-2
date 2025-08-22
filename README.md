# Program-2

num1 = int(input("Enter number: "))
if num1 <= 1:
    print("number is invalid")
else:
    for i in range(2, num1):
        if num1 % i == 0:
            print("number is not prime")
            break
    else:
        print("number is prime")
