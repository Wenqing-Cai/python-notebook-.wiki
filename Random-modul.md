Random.randint(a,b)

#Return a random integer N such that a <= N <= b. Alias for randrange(a, b+1).

random.random()

#Return the next random floating point number in the range [0.0, 1.0).

random.uniform()

#Return a random floating point number N such that a <= N <= b for a <= b and b <= N <= a for b < a.

The end-point value b may or may not be included in the range depending on floating-point rounding in the equation a + (b-a) * random().

random.choice()

#Return a random element from the non-empty sequence seq. If seq is empty, raises IndexError.

random.randrange()

_random.randrange(stop),random.randrange(start,stop[,step])_

Return a randomly selected element from range(start, stop, step). This is equivalent to choice(range(start, stop, step)), but doesn’t actually build a range object.

The positional argument pattern matches that of range(). Keyword arguments should not be used because the function may use them in unexpected ways.