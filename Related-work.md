This project is not inspired by:
* [DFC-VAE](https://arxiv.org/abs/1610.00291v1)
* [facenet VAE](https://github.com/davidsandberg/facenet/wiki/Variational-autoencoder)
* [StarGAN](https://arxiv.org/abs/1711.09020)

although they are prior to this project.

However, the implementation of the network, training and perceptual loss is inspired by [DFC-VAE](https://arxiv.org/abs/1610.00291v1), the implementation of the perceptual loss is inspired by [facenet VAE](https://github.com/davidsandberg/facenet/wiki/Variational-autoencoder), the implementation of the network is inspired by [StarGAN](https://arxiv.org/abs/1711.09020)(Hope nobody feels I copy StarGAN's idea because it obviously much better than this project:) ).

The code structure of spatial_z_vae.py is inspired by Martin [Krasser's dfc-vae code](https://github.com/krasserm/bayesian-machine-learning/blob/master/variational_autoencoder_dfc.ipynb).

In this project, Spatial Z is not the purpose but the means in order to provide enough information in latent vector, anyway spatial latent vector may help to get better reconstruction quality. Spatial Z is not inspired by:
* [Spatial Variational Auto-Encoding via Matrix-Variate Normal Distributions](https://openreview.net/forum?id=ryOBB6g-M)
* [Feature Map Variational Auto-Encoders](https://openreview.net/forum?id=Hy_o3x-0b)
* The comments of above reviews also mentioned [Improving Variational Inference with Inverse Autoregressive Flow](https://arxiv.org/abs/1606.04934)

The implementation is not inspired by them too, but I noticed them existed before I finished this project.

I am not sure if VAE is a hopeful idea than GAN, but the idea of latent vector manipulation is interesting, so I tried this project.

