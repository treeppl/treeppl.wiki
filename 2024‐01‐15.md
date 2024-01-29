Participants: Emma, Mariana, Viktor S, Jan, Fredrik, David

Note-Taker: Emma

1. **Status Update:** 
   - Meeting with Daniel on the 17th of Jan, 17-18 CET, focusing on inference strategies and analysis techniques e.g. alignment. The meeting will be recorded. This will probably be followed by a similar meeting with people from Bouchard-Cotes group, they are interested in implementing their algorithms in TreePPL.
   - David shared the news that operator overloading will be included in the release, thanks to Viktor P and Linnea in David's team. It will work for existing operators. 
   - Gizem has implemented Delayed Sampling now, and is working on optimization.
   - Emma's problem mentioned last week is due to memory limitations: the empirical trees cannot be outputted from TreePPL at the moment due to memory requirements when writing the json files. It was decided that subsampling (current issue #47) needs to be included in the release. Sample compression to be looked into further down the line. 
   - Jan's suggestion of replacing age with branch length was discussed. The group decided that a node should have a list of children, which will make both root nodes and polytomies possible. 

1. **PR's:** 
   - None this week. 

1. **Task Review and Discussion:** 
   - No changes to the task list.
   - Emma proposed setting some meetings in anticipation of the submission target date 1 of March. (Still this date?) Potentially a meeting on the manuscript will be scheduled. 