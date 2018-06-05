Welcome to the python_exercises wiki!
exercise1.py
------------
Expected output @ console : 
A0 = dict(zip(('a','b','c','d','e'),(1,2,3,4,5))) results in :  {'a': 1, 'c': 3, 'b': 2, 'e': 5, 'd': 4}
A1 = range(10) results in :  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
A2 = sorted([i for i in A1 if i in A0]) results in :  []  where A0 :  {'a': 1, 'c': 3, 'b': 2, 'e': 5, 'd': 4}
A3 = sorted([A0[s] for s in A0]) results in :  [1, 2, 3, 4, 5]  where A0 :  {'a': 1, 'c': 3, 'b': 2, 'e': 5, 'd': 4}
A4 = [i for i in A1 if i in A3] results in :  [1, 2, 3, 4, 5]  where A1:  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]  and A3:  [1, 2, 3, 4, 5]
A5 = [[i,i*i] for i in A1] results in :  {0: 0, 1: 1, 2: 4, 3: 9, 4: 16, 5: 25, 6: 36, 7: 49, 8: 64, 9: 81}  where A1 :  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
A6 = [[i,i*i] for i in A1] results in :  [[0, 0], [1, 1], [2, 4], [3, 9], [4, 16], [5, 25], [6, 36], [7, 49], [8, 64], [9, 81]]  where A1 :  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
----------------------------------------------------------------------------------------------------------------