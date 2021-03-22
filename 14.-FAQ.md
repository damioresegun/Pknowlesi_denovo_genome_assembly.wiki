### Why do I have to use so many different conda environments?
- Put simply, some of these tools don't play nice with one another in the same conda environment. Believe me, they break one another due to dependency clashes. 
- The most common form of this dependency break is python versions being incompatible. 
- So I would definitely suggest having the different conda environments for the different stages -- if you are carrying out such stages
### I haven’t used barcodes. What do I do?
- There is certainly a way to do this with this pipeline. Get in contact (damioresegun@gmail.com) or start an issue thread and I can talk you through it.
### Something is broken
- While I have tried my best to make the package able to run with fairly little issues, some known issues may occur.
- While **blobtools** is generally stable, some failure has been seen, mainly to do with not adding the final **blank** line to the text file. So double check this
- **samtools** is known to break somewhat frequently. In my experience, it gives some sort of `libcurl` or `libssl` error. This does tend to occur with samtools v1.7. So if you see such an error, ensure you have samtools 1.11 installed. 
  - If samtools v1.11 is already installed, I would suggest, re-installing samtools v1.10 to see if that fixes it