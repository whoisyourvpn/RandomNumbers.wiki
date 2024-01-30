`import hashlib`
`import random`
`import string`
`from collections import Counter`
`import statistics`

`all_numbers = []`

`# Repeat the process 50 times`
`for _ in range(50000):`
    `# Step 1: Generate a 64-character alphanumeric seed`
    `seed = ''.join(random.choices(string.ascii_letters + string.digits, k=64))`

    `# Step 2: Hash the seed using SHA-256`
    `hashed_seed = hashlib.sha256(seed.encode()).hexdigest()`

    `# Step 3: Generate five random numbers from the hashed seed`
    `random.seed(int(hashed_seed, 16))  # Use the hash as a seed`
    `for _ in range(5):`
        `number = random.randint(1, 111)`
        `all_numbers.append(number)`

`# Count the frequency of each number`
`number_frequency = Counter(all_numbers)`

`# Sort by frequency (high to low)`
`sorted_numbers = sorted(number_frequency.items(), key=lambda x: x[1], reverse=True)`

`# Calculate standard deviation of the frequencies`
`frequencies = number_frequency.values()`
`std_dev = statistics.stdev(frequencies)`

`# Write to results.txt`
`with open("results.txt", "w") as file:`
    `for num, count in sorted_numbers:`
        `file.write(f"Number: {num}, Frequency: {count}\n")`
    `file.write(f"\nStandard Deviation of Frequencies: {std_dev}\n")`

`print("Results and standard deviation have been written to results.txt")`