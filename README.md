# Classification Abstract Scientific Article in Indonesian
##### _Antonius Angga Kurniawan_

![N|Solid](https://www.pngkey.com/png/full/268-2686866_logo-gundar-universitas-gunadarma-logo-png.png)



This system is used to classify abstracts of scientific articles in Indonesian into appropriate disciplinary categories. The system uses a model with a combination of pre-trained BERT model and Artificial Neural Network with 91% accuracy validation value and through a fine-tuned process on the hyperparameters used. The model was built using a dataset of 9000 abstract scientific articles with 9 disciplinary categories. This system can see how much the relationship between one discipline and other disciplines with the probability value displayed.



## Tech

This system uses a number of open source projects to work properly:

- [cahya/bert-base-indonesian-522M](https://huggingface.co/cahya/bert-base-indonesian-522M)
- [Jupyter Notebook](https://jupyter.org/)
- [Bootstrap](https://getbootstrap.com/)
- [Flask](https://flask.palletsprojects.com/en/2.3.x/)
- [Python](https://www.python.org/)

## Installation

This System requires [Python](https://nodejs.org/) to run.

Install the dependencies and devDependencies and start the server.

```sh
cd Implementasi_Web
pip install -r requirements.txt
```

For running server...

```sh
flask --app webapp run
```
