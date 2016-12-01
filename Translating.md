#Translating

OpenATV is an Open Source project, and we welcome community contributions.
One way to help is translate the Image texts into your local language.

## How does it work?

All texts in the image are enclosed in some code and are so allowed to be captured into a POT file.
From this POT file a PO file is created that allows you to give an alternative naming of the text.
For Dutch the PO file will be called nl.po and an translation example could be : 

Original `The sun is shining today`  
Dutch    `De zon schijnt vandaag`

Every night those PO files get converted to a MO file, and that MO file is used in the final image you flash.

## Where do i start?

First download [POedit](https://poedit.net/) from there website.

Second you need the get your hands on the PO file for your language.
The quickest is to download the complete [OpenATV](https://github.com/openatv/enigma2/archive/master.zip) zip file.
Alternatively you could also download a single PO file directly from [here](https://github.com/openatv/enigma2/tree/master/po).  
(Select the PO you want, and at the right-top is a button called `RAW` and save it)

For most languages there is already a PO file created, but in case its not you can create one with Poedit. 

The next step is to update the PO file with the POT file. This ensures that the po file is updated with the latest texts from the OpenATV image.
That can be done by opening the PO file in Poedit and select the option `Catalogue` --> `update from POT file...`. and save.

Now that you have an up-to-date PO file you can start the actual translating.
In the list (1) select the text you want to translate. In box (2) the original text will be shown, and in box (3) you can add your translation.

![1](https://cloud.githubusercontent.com/assets/7928052/20807300/aa283932-b7fe-11e6-8904-a666652cfd4b.png)

Thats about it. ;)


Once you are done with your PO file it has to be uploaded to the OpenATV Github repository, so it can be used in the image the next day.
For novice users it can be a little hard to find there way on how to this on Github. So just upload the file on the [OpenATV forums](http://www.opena.tv/fehlende-oder-falsche-uebersetzungen/22740-translating-menus-new-post.html) , and one of the moderators will upload it for you.


## Can i test my translation?

Yes you can. Poedit automatically creates a MO file next to the PO file.
Simply FTP into your box. and go to `/usr/share/enigma2/po/XX/LC_MESSAGES/enigma2.mo` (the `XX` stand for your language) 
And rename your new MO file to `enigma2.mo` and overwrite it on your box. Restart and you should have the new translations onscreen.

In case no MO file is created, you can create it form the poedit menu. : 

![2](https://cloud.githubusercontent.com/assets/7928052/20807319/be46d4a0-b7fe-11e6-916a-0880db7325ab.png)

## Tips and tricks

As you might know there are more `Open` based images then just `OpenATV`. 
For the most parts they use the same files/texts, so you might could be able to (re)use there translation if its more completed. Simply download there PO for your language and update it with the OpenATV Pot file, and compare it.
However make sure you are crediting the original creator for his work.

Also Poedit provides automatic translation suggestions, but they are not always of good quality.


## Important things to consider while translating.

* Try to stay within the original number of characters for the text, so when 20 characters than try to limit the translation to about the same number. (A longer translation might not fit the field in the GUI.)
* Dont do a simple 1:1 translation, try to describe the function properly.
* Some text does include code, make sure you use that also in the translation.!
