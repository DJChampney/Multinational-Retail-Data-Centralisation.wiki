# Solution to the 'slow loading time' problem for the data retrieved iteratively from an API

Whilst working on the code for the `retrieve_stores_data()` method, I encountered a problem; there didn't appear to be any documentation supplied with the API information, all I had to work with was a set of headers and an API endpoint.

Initially, I tried using a `for` loop in a list comprehension to iterate through each entry, but since the loop had to run hundreds of times with the connection taking place inside the loop, the code was taking up to 3 minutes to execute. I tried a few common methods to connect to multiple endpoints at once, but none of them were compatible with the API. After some research, I discovered that I was able to use the `ThreadPoolExecutor` method of the `concurrent.futures` extension to connect to the API multiple times at once to eliminate the need for a loop.

This, however, presented a new problem. Once the database had been extracted using `ThreadPoolExecutor`, several of the row values had changed to `NaN` and a new series `message` had been created. On the NaN rows, the value in `message` read `Too Many Requests`.

![Example Image](https://github.com/DJChampney/Multinational-Retail-Data-Centralisation/blob/master/image-3.png)


So, with the knowledge of how to retrieve the complete DataFrame in 3 minutes as well as how to retrieve an incomplete DataFrame in a matter of seconds, it was simply a matter of reworking the code with a `while` loop to reduce the block size by 1 if the message column was created.

![Example Image](https://github.com/DJChampney/Multinational-Retail-Data-Centralisation/blob/master/image-4.png)

By incorporating these changes, I was able to cut down the runtime of this method to less than a minute.