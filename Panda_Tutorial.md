# Resources 

[Pandas Tutorial with Movie Ratings](http://www.gregreda.com/2013/10/26/intro-to-pandas-data-structures/)

[Presentation by the Creator of Pandas](https://www.youtube.com/watch?v=MxRMXhjXZos)

[Pandas website, with tons of documentation](http://pandas.pydata.org/)

["Python For Data Analysis" - Written by Wes McKinney, creator of Pandas](http://shop.oreilly.com/product/0636920023784.do)

# Code used in Meeting on 3. February

    ## Import relevant modules
    import pandas as pd
    import numpy as np
    import matplotlib.pyplot as plt 

    ## Defining Series objects and slicing
    series = pd.Series([1,2,3,4,5])
    series[0:3]
    series = pd.Series([1,2,3,4,5], index=['A','B','C','D','E']) # With defined indices
    series['B']
    series[['D','E']]  # Note - need list of indices

    ## Dataframes
    df = pd.DataFrame({'names':['Nick','Bo','Mikkel','Chiara','Jens','Peter'], 'hours':[3,6,1,5,7,3,]})
    df['names']
    df.loc[3]      # Selecting rows needs .loc
    df.loc[[3,4]]  # Note - need list of indices
    df[['hours','names']]  # Similar for columns
    df['lines of code'] = [20,40,10,50,20,80]  # Easy to add columns 
    df.set_index(keys='names')  # Make a column into the indices
    df.set_index(keys='names', inplace=True)  # Careful! Previous line didn't change df
    df.loc['Nick']  # Now can use names as indices

    ## Merging dataframes
    left_frame = pd.DataFrame({'key': range(5),
                               'left_value': ['a', 'b', 'c', 'd', 'e']})
    right_frame = pd.DataFrame({'key': range(2, 7),
                               'right_value': ['f', 'g', 'h', 'i', 'j']})
    pd.merge(left_frame, right_frame, on='key', how='inner')
    pd.merge(left_frame, right_frame, on='key', how='left')
    pd.merge(left_frame, right_frame, on='key', how='right')
    pd.merge(left_frame, right_frame, on='key', how='outer')
    pd.merge(left_frame, right_frame, left_on='key', right_on='key', how='outer')  # Same as above, but can specify different columns in left_frame and right_frame. Can also use keys right_index=True to merge using indices.

    ## More complex stuff. Get data from http://www.gregreda.com/2013/10/26/intro-to-pandas-data-structures/
    # pass in column names for each CSV
    u_cols = ['user_id', 'age', 'sex', 'occupation', 'zip_code']
    users = pd.read_csv('u.user', sep='|', names=u_cols)

    r_cols = ['user_id', 'movie_id', 'rating', 'unix_timestamp']
    ratings = pd.read_csv('u.data', sep='\t', names=r_cols)

    # the movies file contains columns indicating the movie's genres
    # let's only load the first five columns of the file with usecols
    m_cols = ['movie_id', 'title', 'release_date', 'video_release_date', 'imdb_url']
    movies = pd.read_csv('u.item', sep='|', names=m_cols, usecols=range(5))

    ## Quick-look at the data
    ratings.info()
    ratings.describe()
    users.head()
    movies.head(10)
    ratings.tail()

    ## Create one merged DataFrame
    movie_ratings = pd.merge(movies, ratings)
    lens = pd.merge(movie_ratings, users)
    lens.info()

    ## Figure out which movies have the most ratings.
    lens[lens['title'] == lens['title'][0]]  # Look at all rows that review Toy Story
    most_rated = lens.groupby('title').size().sort_values(ascending=False)[:25]  # lens.groupby('title') provides an object that accesses the dataframe in a special way. 

    ## Which movies have the highest rating?
    movie_stats = lens.groupby('title').agg({'rating': [np.size, np.mean]})  # Apply the np.size and np.mean functions to the "grouped" parts of the dataframe
    movie_stats.head()
    movie_stats.sort_values([('rating', 'mean')], ascending=False).head()  # Notice the way of slicing the column using a tuple inside a list

    ## Limit our list to only the movies with at least 100 ratings
    atleast_100 = movie_stats['rating']['size'] >= 100      # Notice another way of slicing the column using two slices. 
    movie_stats[atleast_100].sort_values([('rating', 'mean')], ascending=False)[:25]