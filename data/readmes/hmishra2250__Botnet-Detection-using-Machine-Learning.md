# Botnet detection using machine learning

A **B.Tech research project by Himadri Mishra and Kartik Manchanda** exploring network traffic behavior as a signal for defensive classification. The work brings together a custom traffic-flow feature generator, machine learning and ensemble experiments, and neural network analysis using the ISCX UNB botnet dataset.

The repository preserves the original research notebooks, scripts, supporting documents, and saved experiment outputs. It offers a look at the full project, from defining features to examining model behavior.

## Explore the work

| Area | What is here |
| --- | --- |
| [Main research notebook](Botnet%20Detection%20-%20Extraction,%20Analysis%20and%20ML/Main-Botnet-Bidirectional-Implementation.ipynb) | The original notebook connecting flow analysis and classification work |
| [Custom flow generator](Custom%20Flow%20Generator/) | The project's Python implementation of flow identification and feature extraction |
| [Feature definitions](Custom%20Flow%20Generator/FlowBasedFeatures.txt) | The features used to describe network flows |
| [Analysis and ML experiments](Botnet%20Detection%20-%20Extraction,%20Analysis%20and%20ML/) | Exploratory notebooks and scripts retained in their original organization |
| [Neural network experiments](Botnet%20Detection%20-%20Extraction,%20Analysis%20and%20ML/Deep%20Learning%2030-11/) | Deep learning code, notebooks, and experiment logs |
| [Saved visualizations](Visualizations/) | Training and validation curves from the experiments |
| [Research documents](Botnet-Docs/) | Supporting notes and collected reference material |
| [Bundled ISCX flow meter](ISCXFlowMeter-master/) | The separate flow-meter implementation included for reference |

The project's flow generator was custom-written. The bundled ISCX flow meter is retained as a separate reference, with its [own license](ISCXFlowMeter-master/LICENSE.txt). See the [dependency maintenance note](ISCXFlowMeter-master/DEPENDENCIES.md) for its updated Java dependency declarations and remaining build limits.

## A look inside the experiments

![Training and validation loss from a saved Adadelta neural network experiment](Visualizations/Adadelta/NN_CV1_starter_Iter-200_keras.png)

*A saved training and validation loss curve from the historical experiments. See the [other plots](Visualizations/) and [neural network code and logs](Botnet%20Detection%20-%20Extraction,%20Analysis%20and%20ML/Deep%20Learning%2030-11/) for context.*

## Research context and limits

This is a historical academic project. The original work used the **ISCX UNB botnet dataset** and explored behavior-based classification, ensembles, and neural networks. The repository contains multiple iterations of the analysis rather than a packaged application.

The environment includes legacy dependencies such as SFrame and older Keras and scikit-learn APIs. There is no pinned dependency environment, and the experiments have not been rerun as part of this documentation update. Saved plots and logs describe their original runs. They do not establish performance on present-day traffic or a production deployment.

## Citation

The original project citation is retained below, including its historical commit reference.

```bibtex
@misc{BDMLhmishra2250,
  author = {Himadri Mishra and Kartik Manchanda},
  title = {Botnet Detection using Machine Learning},
  year = {2017},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/hmishra2250/Botnet-Detection-using-Machine-Learning}},
  commit = {60793b9ae60d5bc30fb9738a4365fc7aa1d5064a}
}
```

## License and attribution

Project code is available under the [MIT License](LICENSE.md). Included third-party code, papers, and datasets retain their own licenses and attribution.
