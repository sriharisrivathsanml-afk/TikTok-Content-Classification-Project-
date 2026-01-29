# #**DISCLAIMER** :
**ALL THE ELEMENTS OF THE PROJECT, INCLUDING THE DATASET(S), ARE FICTIONAL. NONE OF THEM ARE ASSOCIATED WITH THE REAL COMPANY . THE PROJECT IS MEANT TO BE A LEARNING EXERCISE FOR WHOMSOEVER CONCERNED.**

# **ABOUT THE PROJECT**
TikTok is a famous social media company that allows users to post videos on their platform .
Users in the app have the ability to report videos and comments that contain user claims . (This project focuses only on videos)
These reported videos are sent to the report - handling team so that TikTok checks them .
However , due to a large number of users , a large number of reports are generated . As a result, it becomes difficult for the team to address the issues quickly .
Hence , the company has built a team , which includes me as a data professional, that is building a Machine Learning model that can classify whether a video contains a claim or an opinion .


# **ABOUT THE DATASET**

The dataset consists of 19382 rows and 12 columns .
The description of the columns is as follows :-    
                      
    1. # -> Video serial number starting from 1
    2. claim_status -> Classifies whether the video comprises of a claim or an   opinion
    3. video_id -> unique identifier of the video
    4. video_duration_sec -> length of the video in seconds
    5. video_transcription_text -> transcript of the video content
    6. verified_status -> identifies whether the TikTok user who published the video is verified or not verified
    7. author_ban_status -> indicates whether the TikTok user who published the video is under review , active or banned
    8. video_view_count -> the number of views obtained by the video
    9. video_like_count -> the number of likes obtained by the video
    10. video_share_count -> the number of shares obtained by the video
    11. video_download_count -> the number of downloads of the video
    12. video_comment_count -> the number of comments on the video

# **SOLUTION PROCESS**

* Import Modules -> Exploratory Data Analysis -> Train Models -> Test and Validate Models -> Deploy the best model 
* Libraries Used : Numpy , Pandas , Matplotlib , Seaborn , scipy, Scikit - Learn, xgboost
* **Note** : An appendix is added for additional reading.

# **REFERENCE LINKS**

Google Colab Notebook Link: https://colab.research.google.com/drive/1jrw1oKUEYZSfrc2MxiCOzf9inkTq9bVp#scrollTo=_MFRSdxiPOFs



