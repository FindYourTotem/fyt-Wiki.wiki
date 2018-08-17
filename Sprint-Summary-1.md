***

## UI/UX (Pierre Villaneuva)
* Created a prototype native iOS app in XCode & Swift.
* Screenshots located in https://github.com/marshdevs/find-your-totem/app/

## ML (Rich Ung, Michelle Liu)
* Found a [QR Code Python Library Package](https://pypi.org/project/qrcode/) and was able to use that to generate a QR Code
* Manually uploaded QR Code into S3 bucket, currently writing a script that generates QR Codes and send it to S3
* Read through documentation recommended by Brad regarding [Number Plate Generation](https://matthewearl.github.io/2016/05/06/cnn-anpr/), specifically about [image generation](https://github.com/matthewearl/deep-anpr/blob/master/gen.py).
* Looks like they leveraged the PIL Python package to make the images, so reading up on the [PIL documentation](https://pillow.readthedocs.io/en/latest/handbook/tutorial.html) in hopes of using that package to merge the QR code into a background.


## Frontend/Backend (Marshall Briggs, Royce Duong)
* Completed an architecture session, outlined the initial service architecture for our app. 
* Opted to store the [People --> Totem --> Location] relationships in a Graph Database, launched an EC2 instance hosting an Apache Tinkerpop instance.
* Currently building a lambda function to utilize the Gremlin Tinkerpop Driver library and serve as a data access API
* Connected initial Lambda function to API Gateway, confirmed initial reads & writes performed successfully and resulted in the desired format.
