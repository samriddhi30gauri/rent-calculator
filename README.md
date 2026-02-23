# rent-calculator


rent=int(input("enter your hostel/flat rent="))
food=int(input("Enter the amount of food ordered="))
electricity_spend=int(input("Enter the total amount of electricity="))
charge_per_unit=int(input("Enter the charge per unit="))
persons=int(input("Enter the number of person living in room/flat="))


total_bill=electricity_spend* charge_per_unit
output=(food + rent +total_bill)//persons
print("Each person will pay=", output)
