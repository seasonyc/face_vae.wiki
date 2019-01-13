Why does VAE generate blurry image?(and why GAN generates sharp?) 

This topic is already discussed even argued hotly. 

Someone focus on the KL loss, someone tried to use a better loss instead of L2 distance. Yes, if we decrease the weight of KL loss, we can get a little better quality. And some experiments like [DFC-VAE](https://arxiv.org/abs/1610.00291v1) have gotten available achievement on the aspect of better loss. However by those works, the generative face is still blurry and common! Currently, the best result of VAE looks to be [IntroVAE](https://arxiv.org/abs/1807.06358), but its reconstructed face is not very like the original one!

I think previous works didn't catch one point -- that is they usually used a small latent dimension: 100, 256, up to 512. Such latent vector might be not enough to represent the original information or not enough for encoder/decoder learning. By contrast, we usually train an overcapacity DNN to fit a function. 

So the encoder is unable to pass enough information through the bottleneck(latent vector) to the decoder, meanwhile gradient descent forces to minimize L2 distance loss(or any other loss), VAE network can only output a mean value~~ that means a blurry and a common image/face.


Then, if we allow enough information to pass through the network, VAE can have a good reconstruction quality, that is what this project did. I adopt a shallow conv network for encoder, a 1x1 conv is appended to that to generate latent vector, here's no flatten and dense to avoid too much computation, and then a shallow upsampling/conv network is connected as the decoder. The channel num of 1x1 conv can be changed to control the information quantity, more latent channels, better reconstruction quality. 


GAN trains a network to learn a mapping from a latent distribution to image, but actually it trains a network to remember the distribution of the image information... so it can generate sharp image details but actually not from the latent vector(more or less from....) 

Either VAE or GAN can generate/translate image with high reconstruction quality if it has enough information of the original image, e.g. StarGAN, attGAN.

A special case is [CVAE-GAN](https://arxiv.org/abs/1703.10155), it can synthesize high quality images in fine-grained categories, such as faces of a specific person or objects in a category. If you read the paper carefully, you can find it actually remembers the features of the specific identity by its G mostly and its E a bit. The paper mentioned inpainting experiment, which just shows the network synthesizes the image without depending on the input! Legacy VAE has similar effect: mask some part of a face, VAE will output full face without any mask. Anyway, CVAE-GAN is a nice work:)



