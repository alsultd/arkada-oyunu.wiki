Welcome to the arkada-oyunu wiki!
liste=["erol","ercan","ali","sami","mehmet","talat","tamer","kemal","barlas","başar","galip","haldun","erdoğan","atilla","yavuz"]
"""kavagalı arkadaşlar oyunu, dikkat "n" atlamalıdır""" 
s=0
n=0
p=0
u=0
v=0
w=0
z=0
A1=[]    
def cıkar():    #bu aşamada bu fonksiyonu kullanmadım, ilerde kullanacağım
    del(A1[:])  #butun listeyi boşaltır
    #print(A1)   
def masa():
    z=n
    if s<14:        
        a=liste[(z)]
        p=s+1+n
        if p>14:
            p=p-15     
        b=liste[(p)]
        u=s+2+n
        if u>14:
            u=u-15
        c=liste[(u)]
        v=s+3+n
        if v>14:
            v=v-15  
        d=liste[(v)]
        w=s+4+n
        if w>14:
            w=w-15       
        e=liste[(w)]    #burada s+n>=11  olunca şaşırıyor!        
        A1=[a,b,c,d,e]
        substring=a
        count=A1.count(substring)
        #print(count)
        if count==2:
            del (A1[:])# çift geçen isim listesini siler       
        if ("talat") in A1 and ("tamer") in A1:
            del (A1[:])        
        if ("ercan") in A1 and ("kemal") in A1:
            del (A1[:])        
        if ("mehmet") in A1 and ("haldun") in A1:
            del(A1[:])            
        else:
            print(A1)
            z=n                 
        #print(("n=",n),("s=",s))# programı takip edebilmem içindir    
while n<11:       
    while s<(15):        
        masa()        
        s=s+1        
    n=n+1
    s=0       
while n>10 and n<15:      
    while s<(15):
        z=n
        a=liste[z]
        p=s+1+n
        p=21-p
        b=liste[p]
        u=s+2+n
        u=21-u
        c=liste[u]
        v=s+3+n
        v=21-v
        d=liste[v]
        w=s+4+n
        w=21-w
        e=liste[w]
        A1=[a,b,c,d,e]
        substring=a
        count=A1.count(substring)
        print(count)
        if count==2:
            del(A1[:])
        if ("talat") in A1 and ("tamer") in A1:
            del (A1[:])
        
        if ("ercan") in A1 and ("kemal") in A1:
            del (A1[:])
        
        if ("mehmet") in A1 and ("haldun") in A1:
            del(A1[:])
        else:
            print(A1)
            z=n        
        #print(z)
        #print(("n=",n),("s=",s))        
        s=s+1
        
        
    n=n+1
    s=0
