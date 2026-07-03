blacklist = ["spam123", "fakeid", "offer99", "abcxyz"]

email_id = input("Enter sender ID: ")

found = False

for item in blacklist:
    if item == email_id:
        found = True
        break

if found:
    print("Spam Email")
else:
    print("Safe Email")
