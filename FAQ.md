## FAQ

Q: Error information "error in GenerateDendritePopulation" pop-up after automatic tracing. No neuron is traced.

A: This error information means that GTree cannot reorganise the traced neurites into completed neuron with tree structure. This often happens when tracing high density neuronal images. We guess that tree structure of target neuron is broken in high density neuronal image. We will address it later. If needed we can also provide GTree which does not reorganise neuron tree structure and only output traced neurites.

Q: Will deep learning module be integrated into GTree?

A: We plan to build client/server connection between GTree and Python-Pytorch rather than integrate it directly. This strategy allow user to customize the deep learning network according to their own data. We will finish it later.

Q: Will linux version continue to develop?

A: Due to the public health emergency, we have to work from home. We have Windows laptop computer to continue developing GTree Windows version, but lack of linux server. The linux release will be delayed.