# Frontend performace
Basically there are 2 types when it comes to frontend performace:
1. loading: How quickly a page becomes usable
2. runtime: How smooth does it run while the user interacts with it

## Metrics to measure performance

### images
the silent thieves of memory <br>
In react, SVGs imported as react components gets converted into React/JavaScript code during build and bundled directly into your JS chunk. so it results in increase of chunk size and you cannot lazy load react component based SVGs
<img width="458" height="154" alt="image" src="https://github.com/user-attachments/assets/d2f26cd1-500a-4c9e-a002-6491e7c8bfaa" />

- The right way to store images is to have them in the frontend repo itself, not in the DB or anywhere where we make a separate API call for it.
- store them as SVGs, they will be in bytes or 1-5 kb in max, if not the worst is to store them as WebPs, anything else will consume lot of space
- lazy load them (the images / components / chunks live in the server not the browser, make HTTP call when it touches the view port) but its a tradeoff, it will significantly improve the initial page load but HTTP requests are made to server while browsing, 
it compromises the runtime performance if you lazy load everything  
<br> remember entire bundle is not sent from the server to the browser, only the necessary and mentioned chunks
