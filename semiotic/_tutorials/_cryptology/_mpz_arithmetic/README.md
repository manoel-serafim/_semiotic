# \_mpz\_arithmetic

MPZ is used to handle integers that exceed the limits of standard data types (like `int` or `long` in C), which typically can only store integers up to a certain number of bits.

MPZ representation uses **limbs**, which are smaller integer units (typically of a fixed size like 32 bits or 64 bits). These limbs are grouped together to form the large number. The size of the number is determined by how many limbs are used, and the actual value is stored as an array of these limbs.
