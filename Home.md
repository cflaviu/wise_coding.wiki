Welcome to the wise_coding wiki!

## The maintenance cost of cast types
`
struct A
{
    int value;
};

a.value = static_cast<int>(float_value);
`

Issue: If we are going to change the type of A::value to uint64_t for example, the type from static cast must be updated too.
Solution: a.value = static_cast<decltype(A::value)>(float_value);
