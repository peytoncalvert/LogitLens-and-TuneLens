Running this code just requires you to run uv sync first then just hit run all in the ipynb file

The logit lens projects each intermediate residual stream through the unembedding matrix. This is basically asking what would the model predict if we stoppped here. 

This is useful for a few reasons, first it lets us see when the correct prediction emerges. 

In my example "The Eiffel Tower is in the city of __" Paris emerges in rank in the final few layers. 

It also helps us see which layers are doing meaningful work, and tells us which layers are responsible when things go wrong. 

The tuned lens improves the logit lens by learnig a per layer transformation. 

Some limitations of these tools is that they are not causal. Oberving token x and layer l doesn't mean layer l necessarily caused that token. 

There is also the problem of superposition, where multiple concepts get imposed on the same residual stream vector. 