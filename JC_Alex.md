Comments on the proposal:
**Revisiting Misallocation Endogeneity issues in measuring total Factor productivity**
https://github.com/jhconning/DevII-fall21/wiki/Alex

This is now a considerably expanded research proposal on new methods for estimating production function parameters from observable firm-level data.  This is long-standing research question in Economics dating to the early days of production function studies but new theory and methods have led to renewed interest.  Estimates of production function parameters and firm-level TFP have been important for example to the large literature following Hsieh-Klennow (2009, henceforth HK) which attempts to measure sector- and economy- wide measures of mis-allocation.  An essential challenge in this literature is how to obtain unbiased estimates given the likely endogeneity of production input decisions and output outcomes -- it seems highly likely that unobserved factors that determine firm input choices (e.g. managerial ability) also determine firm-TFP and hence output.[^1] 

Other studies, building on Olley and Pakes (1996, henceforth OP), Levinsohn and Petrin (2003, LP), Ackerberg et al (2015, AVF) and others make theoretical and statistical assumptions that in principle, allow the researchers to control for the unobserved shock and hence identify and consistently estimate production function parameters in a first stage.  Firm-level TFP can then be estimated as the residual between predicted and actual output.

The proposal sets out these issues in broad terms, and lays out some elements of a proposal to extend existing approaches using machine learning methods. 

The proposal is to use machine learning methods to advance this literature. Two ideas are described.  The first is:

> "using Neural Network to approximate the production function to approximate the production and then predict the value without the bias term, which is like an intercept in the linear regression model." I am however a bit unclear on how using these ML methods would address the main concerns of the literature above. ... The advantage of this model is that we are now not assuming any functional form for the firm level production function."


This is an interesting idea but it brings up a few comments and questions:

- An important focus of the cited literature is to estimate not just TFP but also the parameters of a production function with an assumed functional form (e.g. Cobb-Douglas, CES or other with well known and parsimoniously defined properties). An estimated 'neural network' (NN) production function might give a very good fit but it might also appear as a highly non-linear 'black box' with  from which one might not be able to derive useful properties (e.g. input demand functions with expected behavior).  The question then becomes how to interpret what you've estimated.
- Related to the above, it would seem that the 'better the fit' of the NN 'production function' the lower the size of the estimated residual or measured TFP. If you allow complete flexibility of functional form and allow lots of variables to enter as is often the case with ML then the role of firm-level TFP becomes less and less (the model can explain more and more). This seems a bit like a multi-collinearity problem, without functional form assumptions about the shape of the production function it seems hard/impossible to disentangle what part is 'production function' and what part is firm-level TFP.  Perhaps there is something still to be learned (i.e. which firms have the larger residuals is still, in some sense, a measure of how far away that firm is from some the shared model) but it would seem that there might well be less dispersion in TFP (than what might be estimated off a functional form production function) and hence your measured mis-allocation might be quite different.  

- I'm also not clear on how this idea addresses the identification challenge identified in the literature.  My understanding is the OP, LP, and AVF are all using properties of a family of production functions which imply something about the shape of investment demand or other input demand functions and the unobserved TFP 'shock' of interest. They then invert this function (which is possible only by assuming properties of production functions) in order to 'control' for the shock in a first stage of estimation.  What similar steps can you rely on for identification in your approach?

The second idea is:
>"using NN in the first stage of AVF, which means [fitting] the unknown function $\Phi(k_{it}, l_{it}, m_{it})$ with a NN"

- This idea seems more promising, since it would continue to rely on the functional form production function approach (which it seems should be retained, unless you can adress the concerns above).  You cite Azinovic, Gaegauf,  Scheidegger (2021) but I could not find the reference in the bibliography or the internet.  While my first inclination would be to think that there might not be much space for improvement over the already flexible polynomial fitting methods used in the literature, you point to the NN possibly allowing for kinks and other features that might be important.  This point is worth elaborating. Would such kinks correspond to economically meaningful features such as firms that are facing barriers (e.g. credit or formal/informal thresholds)?

- Where you will find references to ML methods is in the closely  related 'stochastic production frontier' analysis.  My understanding is that this literature has not usually dealt with the endogeneity issues as explicitly as in the literature cited here, but I see quite a few references to using ML methods to guide model selection 

Your final project can be a combination guided literature review/annotated bibliography delving into existing methods and a research proposal.  Depending on how confident you are feeling about your research idea you can re-weight.  

 
[^1]: The error term might include other factors such as measurement error, price-markutps, external factors such as weather or topography, etc that might also complicate estimation.  