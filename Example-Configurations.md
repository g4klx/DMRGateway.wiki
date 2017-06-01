Below is a list of example scenarios and their configurations. Hopefully this will grow in the future.

### MMDVMHost and DVMega hotspot

It's possible to use DMRGateway in conjunction with a DVMega and MMDVMHost based hotspot, to allow simultaneous access to multiple networks.

The MMDVMHost and DMRGateway processes can be running on the same device, however its not mandatory. For reference, a Raspberry Pi model B runs both processes locally without any performance issues.

Remember, the DVMega only supports semi-duplex on time slot 2, so you will have to edit the default configurations accordingly.

![Diagram](http://i.imgur.com/XWj0V6c.png)

<p align="center">
<a href="http://i.imgur.com/XWj0V6c.png" target="_blank">Expand Image</a>
</p>

Below are the example configurations for MMDVMHost and DMRGateway running on the same device. You will need to fill in some of configuration items prior to running either program.

[Example MMDVM.ini](https://gist.github.com/marrold/85c09fd7183e8153b0bea194ede7d5fa)

[Example DMRGateway.ini](https://gist.github.com/marrold/afef5771ab0da156c0237d75f7d20fc0)