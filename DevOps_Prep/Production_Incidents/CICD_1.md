
# The build seems to have run successfully, however - the next stage Release to Dev is failed:

<img width="865" height="759" alt="image" src="https://github.com/user-attachments/assets/d0bd5931-9ceb-47a0-ac90-464535730529" />


that means when this build is getting deployed to dev environment - it got failed, however if you see the build part is successful.  That means you are getting artifact from the build stage, and that is the output of the build stage - which is fine.

then why deploy is failing?
Note: A successful build doesn't mean the deployment would be successful as well

Where exactly the pipeline is failing, that is at the stage where we are trying to deploy to Dev environment. And what actually the error is?

<img width="970" height="746" alt="image" src="https://github.com/user-attachments/assets/e5651d78-d6a3-474f-8eeb-ce51c61ee6d3" />

i.e. the error is: Remote server returned 400 Bad Request error.  What does that mean?  it means that the request was rejected by the server.  and it also tell us that the "invalid payload" sent to the API call

However, it is not telling us what the exact root cause is, now lets looks at the details logs:

Through this pipeline, what is that exactly that we are trying to do?
Ans: We are trying to update the API in APIM.

when I went and saw the detail logs, I see that there was a missing configuration file.  So, I updated the configuartion file with the exact details.

Now, again, I rerun the pipeline with out making any change in my terraform file, in my yaml, etc.  Now, it got successful after rerunning the pipeline again.

What we learned here?
1) Successful build doesn't mean successful deployment
2) By seeing the stage at which the pipeline fails, we dont understand the actual problem
3) To understand the root cause, we have to go through the detailed log
4) Validation: go to the portal and check - if the file that you were trying to deploy is deployed with the latest changes or not?



nmow
