ESPEI reached a point where it is mature enough to re-think its usage. 

I currently usually use it from the command line. In our workshops, we use the single endpoint at `espei.espei_script.run_espei` to run from the notebook.

The APIs for parameter selection and MCMC are well encapsulated in functions. Should those APIs be used more directly? 
One challenge is that the log, in my experience, is best written as a file so it can be referred to later, if necessary. So that removes interactive feedback. Maybe tqdm or something would be good to introduce if the user is in an interactive session.

Other things I like about using the APIs directly is better built in help via docstrings and it empowers users to look under the hood more and be more free to modify scripts or do custom things that the rigid YAML input wouldn't easily allow. 

Another potential issue is HPC, particularly for starting dask clusters. However, I think providing the code can again be illuminating and easier for debugging. If they don't understand what it does, they can still run the code.