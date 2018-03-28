A Chunk is a small square portion in which the virtual territory is subdivided.

## Variables
Each chunk is characterized by:
* a position in the world; a maximum amount of grass _foodmax_ (between 0 and 100);
* a grass growth coefficient _growth\_coeff_, directly proportional to the maximum amount of grass in the chunk;
* a temperature, which varies between -100 (cold) and 100 (warm), constant over time.
Both the temperature and the initial amount of the grass are distributed in the world through Perlin's Simple Noise, a function that assigns values ​​close to neighbouring variables (a more homogeneous "randomization")


You can see two images depicting the world in the absence of creatures, in the first from the thermal point of view (the areas are warmer tend to red, while the colder ones tend to blue), while in the second from the point of view of the distribution of the maximum quantity of food (the dark green areas have little food, while the light green areas have so much food). As you can see, the temperature gradually varies between a chunk and another close, thanks precisely to the simple noise of Perlin. The same applies to the distribution of food quantity. However, at a certain moment, the distribution of food in a chunk may vary, depending on where the creatures have eaten. In the case of a possible death of all creatures, food would grow back to the situation in the picture.