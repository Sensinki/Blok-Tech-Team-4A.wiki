## Why should I Minify and/ or Uglify my code?
Most common reasons are: 
* Reduced file size: By removing unnecessary characters from the code, such as whitespace, and shortening variable and function names, the file size is reduced. This results in faster loading times, improved performance, and an overall better user experience, considering the average attention span is around 0.5 seconds, as Michael mentioned.

* Reduced bandwidth consumption: Transmitting smaller files consumes less bandwidth, which can lead to cost savings, especially for websites or applications with heavy traffic.

* Protection of intellectual property: Minifying or uglifying code can make it more difficult for others to understand. This helps protect the  copyright the code, as it becomes less readable and harder to decrypt. 


I was curious to learn how it worked, so I did some research and discovered that obfuscation is a good approach to secure your code. This is the practice of purposefully changing the source code to make it harder to understand while maintaining functioning. It was great to find that my code still functioned while looking like this:

![image](https://github.com/Sensinki/Blok-Tech-Team-4A/assets/92280247/e90935da-fa84-4c9a-8334-9aa3b55d7bef)
I used  https://obfuscator.io/





### What is the diffrence between minifying and uglifying code?

Minification and uglification are both techniques used to reduce the size of code files, but they serve different purposes and apply different transformations to the code.

**Minification:**
Minification is the process of removing unnecessary characters from the source code without changing its functionality. It focuses on reducing the file size by eliminating whitespace characters (such as spaces, tabs, line breaks) and shortening variable and function names. Minification also involves stripping out comments and unnecessary semicolons. The goal of minification is to make the code more compact and optimized for transmission over the network, improving load times.

**Uglification:**
Uglification goes beyond minification by transforming the code to make it difficult to understand and reverse-engineer. In addition to the techniques used in minification, uglification involves renaming variables and functions with cryptic and meaningless names. It may also introduce other obfuscation techniques like converting code to use complex expressions, replacing strings with encoded values, and restructuring the code flow. The purpose of uglification is to make the code highly unreadable and discourage unauthorized modifications or copying.

While minification is commonly used in production environments to optimize code for performance, uglification is often employed in scenarios where the code needs to be protected from reverse engineering or intellectual property theft.

It's worth noting that the term "uglify" is often used as a synonym for both minification and uglification, so the distinction may not always be strictly observed in casual conversations.



Sources:
* https://www.cloudflare.com/learning/performance/why-minify-javascript-code/
* https://stackoverflow.com/questions/33708197/does-it-make-sense-to-do-both-minify-and-uglify
* https://www.quora.com/What-is-the-difference-between-JavaScript-uglification-and-minification
* https://obfuscator.io/
* ChatGPT

_Geschreven door Donna Stam_

