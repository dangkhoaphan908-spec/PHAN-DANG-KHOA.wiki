import textwrap
from collections import Counter
import math

# 1
def string_length(s):
    return len(s)
print("Bài 1:", string_length("hello world"))

# 2
def char_frequency(s):
    return {char: s.count(char) for char in set(s)}
print(char_frequency('google.com'))

# 3
def first_last(s):
    if len(s) < 2:
        return ''
    return s[:2] + s[-2:]
print(first_last("w3resource"))
print(first_last("w3"))
print(first_last("w"))

# 4
def replace_char(s):
    first = s[0]
    return first + s[1:].replace(first, '$')
print(replace_char("restart"))

# 5
def swap_first_two(a, b):
    return b[:2] + a[2:] + ' ' + a[:2] + b[2:]
print(swap_first_two("abc", "xyz"))

# 6
def add_ing(s):
    if len(s) < 3:
        return s
    if s.endswith("ing"):
        return s + "ly"
    return s + "ing"
print(add_ing("abc"))
print(add_ing("string"))
print(add_ing("go"))

# 7
def not_poor(s):
    not_i = s.find("not")
    poor_i = s.find("poor")
    if not_i != -1 and poor_i > not_i:
        return s[:not_i] + "good" + s[poor_i+4:]
    return s
print(not_poor("The lyrics is not that poor!"))
print(not_poor("The lyrics is poor!"))

# 8
def longest_word(words):
    max_word = max(words, key=len)
    return max_word, len(max_word)
words = ["Python", "Exercises", "Tutorial"]
print(longest_word(words))

# 9
def remove_char(s, n):
    return s[:n] + s[n+1:]
print(remove_char("Python", 2))

# 10
def swap_first_last(s):
    if len(s) < 2:
        return s
    return s[-1] + s[1:-1] + s[0]
print(swap_first_last("python"))

# 11
def exercise_11():
    s = "Python"
    result = s[::2]
    print("Bài 11:", result)
exercise_11()

# 12
def exercise_12():
    s = "This is a test. This test is only a test."
    words = s.lower().split()
    freq = {}
    for word in words:
        word = word.strip(".")
        freq[word] = freq.get(word, 0) + 1
    print("Bài 12:", freq)
exercise_12()

# 13
def exercise_13():
    text = "Hello World"
    print("In hoa:", text.upper())
    print("In thường:", text.lower())
exercise_13()

# 14
def exercise_14():
    items = ["red", "green", "blue", "red"]
    unique_sorted = sorted(set(items))
    print("Kết quả:", ",".join(unique_sorted))
exercise_14()

# 15
def exercise_15():
    def add_tags(tag, content):
        return f"<{tag}>{content}</{tag}>"
    print("Bài 15:", add_tags('i', 'Python'))
    print("Bài 15:", add_tags('b', 'Python Tutorial'))
exercise_15()

# 16
def exercise_16():
    def insert_string_middle(wrapper, word):
        middle = len(wrapper) // 2
        return wrapper[:middle] + word + wrapper[middle:]
    print("Bài 16:", insert_string_middle("[[]]", "Python"))
    print("Bài 16:", insert_string_middle("{{}}", "PHP"))
exercise_16()

# 17
def exercise_17():
    def insert_end(s):
        return s[-2:] * 4 if len(s) >= 2 else s
    print("Bài 17:", insert_end("Python"))
    print("Bài 17:", insert_end("Exercises"))
exercise_17()

# 18
def exercise_18():
    def first_three(s):
        return s if len(s) < 3 else s[:3]
    print("Bài 18:", first_three("ipy"))
    print("Bài 18:", first_three("python"))
exercise_18()

# 19
def exercise_19():
    def get_part_before(s, delimiter):
        return s.split(delimiter)[0]
    url = "https://www.w3resource.com/python-exercises"
    print("Bài 19:", get_part_before(url, '/python'))
exercise_19()

# 20
def exercise_20():
    def reverse_if_multiple_of_4(s):
        return s[::-1] if len(s) % 4 == 0 else s
    print("Bài 20:", reverse_if_multiple_of_4("abcd"))
    print("Bài 20:", reverse_if_multiple_of_4("abcde"))
exercise_20()

# 21
def exercise_21():
    def convert_upper_if_needed(s):
        upper_count = sum(1 for c in s[:4] if c.isupper())
        return s.upper() if upper_count >= 2 else s
    print("Bài 21:", convert_upper_if_needed("PyTHon"))
    print("Bài 21:", convert_upper_if_needed("Python"))
exercise_21()

# 22
def exercise_22():
    s = "python"
    sorted_s = ''.join(sorted(s))
    print("Bài 22:", sorted_s)
exercise_22()

# 23
def exercise_23():
    s = "This is a line.\nThis is another line."
    print("Bài 23:", s.replace("\n", " "))
exercise_23()

# 24
def exercise_24():
    def starts_with(s, prefix):
        return s.startswith(prefix)
    print("Bài 24:", starts_with("Hello world", "Hello"))
    print("Bài 24:", starts_with("Hi world", "Hello"))
exercise_24()

# 25
def exercise_25():
    def caesar_encrypt(text, shift):
        result = ""
        for char in text:
            if char.isalpha():
                base = ord('A') if char.isupper() else ord('a')
                result += chr((ord(char) - base + shift) % 26 + base)
            else:
                result += char
        return result
    print("Bài 25:", caesar_encrypt("ABC", 3))
    print("Bài 25:", caesar_encrypt("xyz", 3))
    print("Bài 25:", caesar_encrypt("Hello, world!", 5))
exercise_25()

# 26
def exercise_26():
    s = "This is a very long sentence that we want to format so it fits nicely within a width of 50 characters."
    print("Bài 26:")
    print(textwrap.fill(s, width=50))
exercise_26()

# 27
def exercise_27():
    s = '''    This is line one.
        This is line two with indent.
    This is line three.'''
    print("Bài 27:")
    print(textwrap.dedent(s))
exercise_27()

# 28
def exercise_28():
    s = "Line 1\nLine 2\nLine 3"
    prefixed = textwrap.indent(s, prefix=">> ")
    print("Bài 28:\n", prefixed)
exercise_28()

# 29
def exercise_29():
    s = "This is the first sentence. This is the second."
    print("Bài 29:")
    print(textwrap.fill(s, initial_indent=">>> ", subsequent_indent="    "))
exercise_29()

# 30
def exercise_30():
    num = 3.1415926
    print("Bài 30: {:.2f}".format(num))
exercise_30()

# 31
def exercise_31():
    num = 3.14
    print("Bài 31:", "{:+.2f}".format(num))
    num = -3.14
    print("Bài 31:", "{:+.2f}".format(num))
exercise_31()

# 32
def exercise_32():
    print("Bài 32: {:+.0f}".format(3.14))
    print("Bài 32: {:+.0f}".format(-3.14))
exercise_32()

# 33
def exercise_33():
    num = 42
    print("Bài 33: {:05d}".format(num))
exercise_33()

# 34
def exercise_34():
    num = 42
    print("Bài 34: {:*<5d}".format(num))
exercise_34()

# 35
def exercise_35():
    num = 1234567.89
    print("Bài 35: {:,.2f}".format(num))
exercise_35()

# 36
def exercise_36():
    value = 0.875
    print("Bài 36: {:.2%}".format(value))
exercise_36()

# 37
def exercise_37():
    s = "Hi"
    print("Bài 37:")
    print(f"{s:<10}← left")
    print(f"{s:^10}← center")
    print(f"{s:>10}← right")
exercise_37()

# 38
def exercise_38():
    s = "hello world, hello python"
    count = s.count("hello")
    print("Bài 38:", count)
exercise_38()

# 39
def exercise_39():
    s = "Python"
    print("Bài 39:", s[::-1])
exercise_39()

# 40
def exercise_40():
    s = "Hello world from Python"
    print("Bài 40:", ' '.join(reversed(s.split())))
exercise_40()

# 41
def exercise_41():
    s = "hello world"
    chars_to_remove = "ole"
    result = ''.join(c for c in s if c not in chars_to_remove)
    print("Bài 41:", result)
exercise_41()

# 42
def exercise_42():
    s = 'thequickbrownfoxjumpsoverthelazydog'
    freq = Counter(s)
    print("Bài 42:")
    for char, count in freq.items():
        if count > 1:
            print(f"{char} {count}")
exercise_42()

# 43
def exercise_43():
    width = 23.5
    height = 53.3
    area = width * height
    radius = 7
    depth = 10
    volume = math.pi * radius**2 * depth
    print(f"Bài 43: Diện tích hình chữ nhật là {area:.2f}cm\u00b2")
    print(f"Bài 43: Thể tích hình trụ là {volume:.3f}cm\u00b3")
exercise_43()

# 44
def exercise_44():
    s = "w3resource"
    print("Bài 44:")
    for index, char in enumerate(s):
        print(f"Ký tự '{char}' ở vị trí {index}")
exercise_44()

# 45
def exercise_45():
    s = "The quick brown fox jumps over the lazy dog"
    import string
    is_pangram = set(string.ascii_lowercase).issubset(set(s.lower()))
    print("Bài 45:", is_pangram)
exercise_45()

# 46
def exercise_46():
    s = "The quick brown fox jumps over the lazy dog."
    print("Bài 46:", s.split())
exercise_46()

# 47
def exercise_47():
    def lower_first_n(s, n):
        return s[:n].lower() + s[n:]
    print("Bài 47:", lower_first_n("PYTHONPROGRAM", 5))
exercise_47()

# 48
def exercise_48():
    s = "32.054,23"
    trans = s.maketrans(".,", ",.")
    print("Bài 48:", s.translate(trans))
exercise_48()

# 49
def exercise_49():
    s = "Hello world, Python is awesome!"
    vowels = "aeiouAEIOU"
    count = sum(1 for char in s if char in vowels)
    print("Bài 49: Số nguyên âm là", count)
exercise_49()

# 50
def exercise_50():
    s = "example.com/file.html"
    head, sep, tail = s.rpartition('/')
    print("Bài 50:", tail)
exercise_50()
