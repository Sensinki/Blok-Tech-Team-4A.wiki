This project didn't turn out as expected, but I invested a lot of time in it, so I wanted to share my experience in this wiki.

Three.js is a widely used JavaScript library for creating and displaying 3D computer graphics in web browsers. It offers a high-level API that simplifies working with WebGL, a low-level graphics rendering technology. With Three.js, developers can easily build interactive and visually appealing 3D applications, games, visualizations, and virtual reality experiences on the web.

I highly recommend checking out some examples to see the amazing things you can do with it: https://threejs.org/examples/#webgl_animation_keyframes

I've been wanting to explore Three.js in depth for a while, and I thought now might be the right time to give it a try. So, I started by downloading a model from Sketchfab and the standard Three.js code, which consists of over 20,000 lines. Fortunately, I didn't have to write it all myself. After some time, I managed to make it work, and I was quite excited about it. However, I initially used an HTML page, so I had to switch to Handlebars, and that's when the trouble began. But this is the result witn HTML:


https://github.com/Sensinki/Blok-Tech-Team-4A/assets/92280247/0520d86a-5ed0-4528-a439-e3e67a89f673


When I imported the code, the main Three.js code (over 35,000 lines) produced 2,000 errors! Usually, I don't use the auto-fix feature from eslint, but this time I did, which reduced the number of errors to 800+. I had to fix those errors manually to make the code work properly and error-free. Unfortunately, that's when I decided to give up. Nevertheless, here's a video showcasing the site I created.

The code in question: <br>
<img width="679" alt="Schermafbeelding 2023-06-15 om 12 30 41" src="https://github.com/Sensinki/Blok-Tech-Team-4A/assets/92280247/32c5fa84-e6af-4df3-a2c5-35426036edff">


The errors:
![image](https://github.com/Sensinki/Blok-Tech-Team-4A/assets/92280247/7b4cee96-6022-430e-ae99-3c7ec31bf280)


_Geschreven door Donna Stam_