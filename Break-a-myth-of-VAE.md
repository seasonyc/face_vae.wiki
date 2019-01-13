Why does VAE generate blurry image?(and why GAN generates sharp?) 

This topic is already discussed even argued hotly. 

Someone focus on the KL loss, someone tried to use a better loss instead of L2 distance. Yes, if we decrease the weight of KL loss, we can get a little better quality. And some experiments like [DFC-VAE](https://arxiv.org/abs/1610.00291v1) have gotten available achievement. However the generative face is still blurry and common! Currently, the best result of VAE looks to be [IntroVAE](https://arxiv.org/abs/1807.06358), but the reconstructed face is not very like the original face!

I think previous works didn't catch one point

Another kind of ideas is to combine VAE and GAN, E.g. [CVAE-GAN](https://arxiv.org/abs/1703.10155) have a nice result, I will talk about it later.



