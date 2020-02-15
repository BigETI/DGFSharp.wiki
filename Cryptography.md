# Cryptography

## Encryption

Strings in a DGF files are encrypted with an absolutely weak encryption algorithm.

An encrypted string is a hexadecimal representation of an encryption result of an input string, therefore an encrypted string is always 2x longer than its input string.

### Algorithm

Encrypting a string has to be done in a sequential order from left to right.

Each element is XOR'ed (exclusive or) with the current seed value and stored as a seed for the next operation. The seed value is always initialized with `0xCB`.

At the end the result has to be converted into a hexadecimal string, where characters from `A` to `F` are upper case.

```
seed := 0xCB

for index := 0 to length(input) - 1 do

    seed := input[index] xor seed

    output[index] := seed

end

return convert_to_hex_string(output)
```

## Decryption

Decryption is somewhat the same as the encryption algorithm, because at the end elements are XOR'ed (exclusive or) with each other.

### Algorithm

A decryption algorithm compared to the encryption algorithm can be run in parallel, where each character pair (high and low byte characters) and previous character pair (previous high and low byte characters) have to be converted to bytes and XOR'ed (exclusive or). The first character pair (high and low byte characters) byte just needs to be XOR'ed (exclusive or) with `0xCB`.

```
parallel for index := 0 to length(output) - 1 do

    input_byte := to_byte(concatenate(input[index / 2], input[(index / 2) + 1]))

    if index > 0 then
        previous_input_byte := to_byte(concatenate(input[(index - 1) / 2], input[((index - 1) / 2) + 1]))
    else
        previous_input_byte := 0xCB
    end

    output[index] := previous_input_byte xor input_byte

end

return convert_bytes_to_string(output)
```

Alternatively a non-parallelized version could look like this:

```
previous_input_byte := 0xCB

for index := 0 to length(output) - 1 do

    input_byte := to_byte(concatenate(input[index / 2], input[(index / 2) + 1]))

    output[index] := previous_input_byte xor input_byte

    previous_input_byte := input_byte

end

return convert_bytes_to_string(output)
```