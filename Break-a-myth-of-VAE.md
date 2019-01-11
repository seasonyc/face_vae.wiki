Why does VAE generate blurry image?(and why GAN generates sharp?) 

This topic is already discussed even argued hotly. 

Someone focus on the KL loss, someone tried to use a better loss instead of L2 loss. Yes, we can get some better quality if we decrease the weight of KL loss, or use perceptual loss. But we still get a blurry common face!
Another kind of ides is to combine VAE and GAN, yes, we get sharp image now, but the reconstructed face is not very like the original face! E.g. [IntroVAE](https://arxiv.org/abs/1807.06358).


[CVAE-GAN](https://arxiv.org/abs/1703.10155) have got a very perfect result, I will talk about it later.
