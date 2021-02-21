Rotating chains can be added to bikes (technically any vehicle). The chain speed is derived from the speed of the rear wheel.

Create a parent or dummy called `fc_chain` and add your chain models as a child. Place all the chains to the position where you want them to appear in-game. The number of chain models isn't limited. Although for smoother animation using more is better. <br/><br/>
![](https://i.ibb.co/MZQh3fH/image.png)   <!--![](https://i.ibb.co/xCsFG0Q/image.png)<br/><br/>-->

Be careful about the order of the models, it's important here. For forwarding chain animation models from top to bottom will be used. So it'll be like this 1,2,3,4 etc. For backward or reversing animation models from bottom to top will be used. So in our case 4,3,2,1 etc. The models need to be specifically designed so that they contain the next movement sequence from its previous model.<br/><br/>
<img src="https://media1.giphy.com/media/10zX1dQg9wN4zu/source.gif" width="40%">