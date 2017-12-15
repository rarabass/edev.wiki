Getting a substring using Index or Range
Various methods to get a substring identified by an index or range:

var template = "<<<Hello>>>"
let indexStartOfText = template.index(template.startIndex, offsetBy: 3) // 3
let indexEndOfText = template.index(template.endIndex, offsetBy: -3)    // 8
let subString1 = template.substring(from: indexStartOfText)  // "Hello>>>"
let subString2 = template.substring(to: indexEndOfText)      // "<<<Hello"

let rangeOfHello = indexStartOfText ..< indexEndOfText
let subString3 = template.substring(with: rangeOfHello)      // "Hello"
let subString4 = template.substring(with: indexStartOfText..<indexEndOfText)

if let range3 = template.range(of: "Hello") {
  template[range3] // "Hello"
}
Getting a Prefix or Suffix
If you just need to drop/retrieve elements at the beginning or end of a String:

let digits = "0123456789"
let tail = String(digits.characters.dropFirst())  // "123456789"
let less = String(digits.characters.dropFirst(3)) // "3456789"
let head = String(digits.characters.dropLast(3))  // "0123456"

let prefix = String(digits.characters.prefix(2))  // "01"
let suffix = String(digits.characters.suffix(2))  // "89"

let index4 = digits.index(digits.startIndex, offsetBy: 4)
let thru4 = String(digits.characters.prefix(through: index4))  // "01234"
let upTo4 = String(digits.characters.prefix(upTo: index4))     // "0123"
let from4 = String(digits.characters.suffix(from: index4))     // "456789"
