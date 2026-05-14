# Lab 1

### Gaurav Bal 21136057

#### In the first few lectures, I learned the history of web development and its development over the last few decades. One thing I am slightly confused about is type coercion and strict equalities.

```javascript
0.1 + 0.2
typeof null
[] == false
`five sqaured is ${10 ** 2}`
```

```
0.30000000000000004
'object'
true
'five squared is 25'
```

### Key Takeaways

- Floating point math is not precise: '0.1 _ ' 0.2' does not equal '0.3'
- 'typeof null' returns '"object"' - a known JavaScript bug thats kept for backward compatibility
- '[] == false' is 'true' because loose quality ('==') coerces both sides to numbers
- Template literals use `${}` to embed any expression directly in a string
