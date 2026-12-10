# Question-1
sensor1 = float(input("Enter distance from Sensor 1 (cm): "))
sensor2 = float(input("Enter distance from Sensor 2 (cm): "))
sensor3 = float(input("Enter distance from Sensor 3 (cm): "))

distances = [sensor1, sensor2, sensor3]

nearest = min(distances)

if nearest == sensor1:
    print("Nearest obstacle detected by Sensor 1")
elif nearest == sensor2:
    print("Nearest obstacle detected by Sensor 2")
else:
    print("Nearest obstacle detected by Sensor 3")

print("Nearest obstacle distance:", nearest, "cm")
