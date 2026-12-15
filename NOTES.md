# Execution notes

- Autoencoder data is downloaded through torchvision (CIFAR-10 and Oxford-IIIT Pet).
- The autoencoder distance exercise uses learned representations, rather than standard Inception-feature FID.
- GAN, flow and diffusion experiments require CelebA. The local `celeba.py` helper is included; use `data/celeba` or adapt paths to your dataset location.
- Checkpoints and source datasets are not included. GPU training may be needed.

## Maintenance

Two small corrections were made when preparing these submissions: initialize the encoder's `nn.Module` base class, and pass complete image batches to the DDPM training loop. No new scores or training results are claimed.

## About the notebooks

These are Mariia Tsisaruk's HSE coursework submissions. They combine course-provided prompts and starter code with student implementations and analysis. Original credits and citations remain in the notebooks; no blanket license is added to third-party teaching materials.

Use a separate Python environment for each assignment and install the packages imported by its notebook. Run Jupyter from the topic directory. Outputs and execution metadata are cleared; model training and external-data experiments have not been rerun during organization.
