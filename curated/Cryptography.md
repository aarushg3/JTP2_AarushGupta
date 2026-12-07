# Challenge 1 - Prime Suspects
## Description
- I was given 2 files, one txt file with n and suspects 1,2 and 3. the other file was a python file which showed what suspects 1, 2 and 3 were.

## Flag
- L4ugh{00ps_y0u_c4ught_r00t_me}

## Solve
- i solved this mainly in a notebook. i had to read some theory regarding modular arithemetics and rsa cryptography before doing this. i first wrote suspect1 = pow(1234*p + q, 4321, n) as suspect1 ≡ (1234p+q)^4321 (mod n) . i simplifed this to the form of suspect1 ≡ (1234p)^4321 (mod q). similarly i simplified suspect2 = pow(p**2 + 1234, q, n) to suspect2 ≡ p^2 + 1234 (mod q). then i tried to find a number X which was a multiple of q so that gcd(X,n)=q. now i could write 0 ≡ p2 + 1234 - suspect2(mod q) and 0 ≡ (1234p)^4321 - suspect1 (mod q). Now i had 2 equations and one variable to eliminate so i eliminated p and got the variable X = ((1234^8642) * (suspect2-1234)^4321 - suspect1^2). then i wrote a simple python program to calculate the gcd, which was q, and p and then d and then finally the encrypted message using a python program.

- code
```
import math
from Crypto.Util.number import long_to_bytes

s2=15471195868740783618434039853444325091271961027566455380499276767098755025135594696728733163606916023568535782480341237444034508459734566848020061886214821897207138082654569949589331097642340763425757407284917986100913980642765560090771257023522726807588417681283124019065392862167108175329291155234133431256495186165800850480939395948647023937960370587015180526235807164349620200372082282153041480140456912677691184030985478987260144919138692599055396440254136094165144465177387897117241518119002151156994012940982185071384104913576348164605987962727398059082040045985921247609152298846513278146669552901243070877548
s1=5481486211302967857769378509759769524898893113769798571566110518298239375346559533567130904334120310259073521689660742329402669803133955525980601074061060366523204309605656941088516563019896350744848647220202699971933873327122537767517470710991239051145546233486350769062812973389594972516798683040238948422580474396838973908938438667987996165190322222109916886919741191377317838047550364750510197486200306552822564654524636230517193400552655480382550090475112152259065912376331879070271050217631265029575688136893103014397737263756000822849774077743242156386781732974791603691819070298846187429459320822647710620293
n=19839772406592038190388369555693240762538001200560061266337400393390156583067094925964221108025393509323129492181808800544023673275469504815756943291095595848265120220669476825666894482813540241527304775449458006280511430395083776478716286901666159754102681493836770408600291259628536040434644542060008861460420239246675790014643348741981881010487160862738716411889615506716421080697468265585927037843912107880024620419353850828958766380546515595072180248367832537298679740790910760381847091223213725252496813564585753065499199756614019421519942263274322634395687433695110598812240962419691874373000201021934599758797
q=math.gcd((1234**8642)*(s2-1234)**4321-s1**2,n)
e=65537
print("q=",q)
p=n//q
print("p=",p)
phi=(p-1)*(q-1)
d=pow(e,-1,phi)
s3=19399106641059719430021192160300204748154013890459468255719373754354019167820792318092409182406115115530722200666728245446889796562750491115857160508014999883632529321252844540803747198849908691018558610987780941352925318030705567748409124616428965718613582321101358603980688505770743832166552232290945499674026703080355911673609019440196413604866135380765992660957896795208203543126720721831806050402994470347462682914357117859227310008496022278900904627608587245076871675416071315270832931533605319537498860164513939297842228067992324510225950750517047989392427879860701099273608883718222060264811834053566449919927
message=pow(s3,d,n)
print("decoded message=",long_to_bytes(message))
```

## New Concepts
- fermats little theorem which in simple terms states that x^q (modq) = x given that q is a prime number and x is any integer.
- for non prime numbers, fermats little theorem can be modified such that if n=pq then a^b ≡ 1 mod(n) where b is a multiple of (p-1) and (q-1) and a is such that a does not share a factor with p or q
- given that for a ≡ b (mod n) and q is a factor of n, then a ≡ b (mod q) since n divides (a-b) and q divides n so q must also divide (a-b)
- a + q (mod q) ≡ a , this means that terms of q which are added to the expression can be removed since q mod q ≡ 0
- in rsa systems if we have a the primes as p and q, then we can find a multiple of q such that X is divisible by q but not by p which gives us the result gcd(X,pq=n)=q

## Tangents
- i tried solving the challenge without looking at the resources or learning something about modular arithemetics which caused me to be stumped for a long time
- since this was my first time dealing with modular arithemetics i struggled while solving the stuff.




# Challenge 2 - All stars align
## Description
- I was given 2 files, one txt file with a list of numbers and the other file was a python file which showed how the list was made.

## Flag
- nite{r3s1du35_f4ll1ng_1nt0_pl4c3}

## Solve
- i started this challenge out by writing everything i could infer from the code onto a notebook. i then started thinking using the knowledge i had that what could these conditions possibly mean. however that got me nowhere. then i searched up what this condition means pow(int(output[i]),(p-1)//2,p) == 1 . then i started learning about quadratic residues, Legendre symbols, Eulers criterion, etc. in the code, the if block checked for if the binary was 1 or 0 and then decided the output, so i also had to make some conditions through which i can test the output and decide if it was a 1 or a 0. since the random integer a stays constant, i dont need to calculate that and i cant calculate x or y since they are truly random so i had to think something else. i then used the property in Legendre notation that (ab/p)=(a/p)(b/p) so i could write output[i] as (a/p)(x/p) or (a/p)(y/p) depending on output[i]. since a and p are constants, (a/p) is also a constant with either a value of 1 or -1 and since x is a quadratic residue and y is a quadratic non residue, (x/p) and (y/p) are always 1 and -1 respectively. so i took both cases and made 2 possible outcomes. so if (a/p) == 1, then if (output[i]/p) = 1, then that means (a/p) was multiplied by (x/p) and hence the bit was 0. similarly if (a/p) ==  -1, and if (output[i]/p) == -1 , then that means (a/p) was multiplied by (x/p) and the bit was 0. so coding that logic i wrote-

- code
```
from Crypto.Util.number import *
out=open('out.txt')
output=out.read().strip()
output=output.strip('[]')
output=output.split(',')
p=9129026491768303016811207218323770273047638648509577266210613478726929333106121387323539916009107476349319902011390210650434835260358014251332047605739279
A=''
B=''

# When a/p = 1
for i in range(len(output)):
    if pow(int(output[i]),(p-1)//2,p) == 1 :
        A+='0'
    else:
        A+='1'

# When a/p = -1
for i in range(len(output)):
    if pow(int(output[i]),(p-1)//2,p) == 1 :
        B+='1'
    else:
        B+='0'

A=int(A,2)
B=int(B,2)

A=long_to_bytes(A)
B=long_to_bytes(B)

print('Possibility 1 :' , A )
print('Possibility 2 :' , B )
```

## New Concepts
- what are quadratic residues
- what are quadratic non residues
- what is the Legendre symbol 
- properties of Legendre symbol
- what are Euluer's criterion

## Tangents
- i tried solving this without reading the theory required hence wasting a lot of time
- i was sometimes using things like a/p and x/p as fractions in my head since Legendre symbols are new to me
- i had some trouble with extracting the output of the file as a list, it took me some trial and error to do so




# Challenge 3 - Quixorte
## Description
- I was given 2 files, a png file which had all its bytes encrypted and a python file which contained the code to the encryption

## Flag
- nite{t0_b3_X0R_n0t_b3333}

## Solve 
- i started with looking at the python file. i saw that it encrypts the png image bytes in two ways, it first rotates every bit of the byte, and then it performs a XOR operation. the rotate function rotates the bits of a byte to the right by the value of i and the &0xFF strips off everything except the bits keeping the byte at 8 bits. then the encrypt functions perfroms XOR over a window of they key bytes. in the first iteration, bytes 0-7 are XORed and in the next iteration bytes 1-8 are XORed so each byte is XORed multiple times. since the original file was a png, i already knew that the first 8 bytes should be 89 50 4E 47 0D 0A 1A 0A hence i thought i could somehow use these bytes to recover the key. so similar to the encryption, i first rotated these bytes and then XORed it with the corresponding encrypted byte. i stored the results in a list, p. now p[0] was key[0], p[1] was key[0] ^ key[1], p[2] was key[0] ^ key[1] ^ key[2] and so on. now we know that XORing something with itself gives 0 so using that i knew p[0] was key[0] , p[1] ^ p[0] = key[0] ^ key[1] ^ key[0]. this causes both instances of key[0] to cancel out and only key[1] remains. similarly we get all the other key bytes. after recovering the key, i made a bytearray of the file and ran the same next xor loops on it since XORing with the same thing cancels the effect. after that i rotated every byte undoing the original rotation and then i finally saved the output png, which aftern opening gave me the flag.

- code
```
from Crypto.Util.number import *
out=open("quote.png.enc","rb")
output=out.read()

def rotate(f,i):
    return ((f>>(i%8))|(f<<(8-i%8))) & 0xFF

def derotate(f,i):
    return ((f<<(i%8))|(f>>(8-i%8))) & 0xFF

png=b'\x89PNG\r\n\x1a\n'

p=[]
for i in range(8):
    p.append(output[i] ^ rotate(png[i],i))

key=bytearray()
key.append(p[0])
for i in range(1,8):
    key.append(p[i] ^ p[i-1])

print(f"Found key: {key.hex()}")

dec=bytearray(output)
for j in range(len(dec) - 8 + 1):
    for k in range(8):
        dec[j+k] ^= key[k]

for i in range(len(dec)):
    dec[i]=derotate(dec[i],i)

with open("quote.png.dec","wb+") as f:
    f.write(dec)

print(dec.startswith(png))
```

## New concepts 
- what is a known plaintext attack
- how the fixed signature of a file can help recover an encryption key
- difference between a bit shift and a bit rotation
- how to reverse a right rotation using a left rotation
- use of & 0xFF to keep the result within 8 bits
- how os.urandom(8) generates an 8 byte random key
- how overlapping xor windows affect each byte
- properties of xor, a ^ a = 0 and a ^ 0 = a
- why the operations used during encryption have to be undone in reverse order
- why having a large key space does not help if the encryption leaks the key

## Tangents
- i initially tried brute forcing a single byte key and guessing the rotation. this did not work since the key had 8 independent bytes and the rotation depended on the position. after understanding the xor loops properly, i could recover the key directly without brute force.





# Challenge 4 - Marin's Secrets
## Description
- I was given 2 files, an output file which contained some numbers n,e and c and a python file which contained the encryption

## Flag
- crypto{Th3se_Pr1m3s_4r3_t00_r4r3}

## Solve
- Inside the python file, i noticed a get_prime function which shifts the bits of the variable power to left by 1 after each iteration. that's the same as multiplying the number by 2 after each iteration. then i noticed the number being returned was prime - 1 which could be rewritten as 2^secret - 1 and these numbers are called mersenne primes. so the numbers p and q are just mersenne primes. since there exist only a few mersenne primes, i just tried out each one. as soon as i found the smallest mersenne prime which divided n, i got my values of p and q. using those, i calculated d and phi and using that i decipher the encrypted message c.

- code
```
from Crypto.Util.number import *

n=658416274830184544125027519921443515789888264156074733099244040126213682497714032798116399288176502462829255784525977722903018714434309698108208388664768262754316426220651576623731617882923164117579624827261244506084274371250277849351631679441171018418018498039996472549893150577189302871520311715179730714312181456245097848491669795997289830612988058523968384808822828370900198489249243399165125219244753790779764466236965135793576516193213175061401667388622228362042717054014679032953441034021506856017081062617572351195418505899388715709795992029559042119783423597324707100694064675909238717573058764118893225111602703838080618565401139902143069901117174204252871948846864436771808616432457102844534843857198735242005309073939051433790946726672234643259349535186268571629077937597838801337973092285608744209951533199868228040004432132597073390363357892379997655878857696334892216345070227646749851381208554044940444182864026513709449823489593439017366358869648168238735087593808344484365136284219725233811605331815007424582890821887260682886632543613109252862114326372077785369292570900594814481097443781269562647303671428895764224084402259605109600363098950091998891375812839523613295667253813978434879172781217285652895469194181218343078754501694746598738215243769747956572555989594598180639098344891175879455994652382137038240166358066403475457
e= 65537
c= 400280463088930432319280359115194977582517363610532464295210669530407870753439127455401384569705425621445943992963380983084917385428631223046908837804126399345875252917090184158440305503817193246288672986488987883177380307377025079266030262650932575205141853413302558460364242355531272967481409414783634558791175827816540767545944534238189079030192843288596934979693517964655661507346729751987928147021620165009965051933278913952899114253301044747587310830419190623282578931589587504555005361571572561916866063458812965314474160499067525067495140150092119620928363007467390920130717521169105167963364154636472055084012592138570354390246779276003156184676298710746583104700516466091034510765027167956117869051938116457370384737440965109619578227422049806566060571831017610877072484262724789571076529586427405780121096546942812322324807145137017942266863534989082115189065560011841150908380937354301243153206428896320576609904361937035263985348984794208198892615898907005955403529470847124269512316191753950203794578656029324506688293446571598506042198219080325747328636232040936761788558421528960279832802127562115852304946867628316502959562274485483867481731149338209009753229463924855930103271197831370982488703456463385914801246828662212622006947380115549529820197355738525329885232170215757585685484402344437894981555179129287164971002033759724456

k=2
while (n%(2**k-1)!=0):
    k+=1

p=2**k-1
q=n//p

phi=(p-1)*(q-1)
d=pow(e,-1,phi)
decrypt=pow(c,d,n)
decrypt=long_to_bytes(decrypt)
print(decrypt)
```

## New Concepts 
- none since i already knew about mersenne primes

## Tangents
- None, the challenge was pretty straight forward



# Challenge 5 - SpAES Oddity ( Docker )
## Description - 
- im given a few files. one being the challenge file which takes my input in hex, sticks the flag right after it, encrypts the whole thing with AES and gives me back the ciphertext and only odd length inputs are allowed.

## Flag
- nite{D4v1d_B0w13-s_0dds_w3r3_n3v3r_1n_y0ur_f4v0r}

## Solve
- I first read chall.py to understand what the server was doing. it takes my input, checks that the length is odd, adds the flag after it, pads it to a multiple of 16 and encrypts it with AES in ECB mode using a random key. the secret.py they gave was just a sample with a fake flag nite{dddd...333} and a random key, so i knew i couldn't get the key and had to attack the encryption itself. i looked up what ECB mode is and got to know that it splits the plaintext into 16 byte blocks and encrypts each block separately with the same key. this means that the same 16 byte plaintext block always gives the same ciphertext block. i then searched for attacks on ECB and found the "byte at a time" attack. in this attack you send just enough padding so that only one unknown byte of the flag lands at the end of a block, save that ciphertext block, then try every possible character in that last spot until the ciphertext matches. the problem was the odd length check. a guess block is 16 bytes, which is even, so the server rejects it. also the padding length changes by one every time you recover a byte, so half of my padded inputs would be even and get rejected too. after thinking about it for a while, i realized i could recover two bytes at a time instead of one. i leave two unknown bytes at the end of a block, so the block is 14 known bytes plus 2 unknown bytes. the padding then becomes (14 - len(flag)) % 16 A's. the flag starts as nite{, which is 5 characters, and grows by 2 every round, so its length is always odd. 14 minus an odd number is always odd, so the padding always passes the check. for the guess, i send the 14 known bytes, a 2 character guess and one extra "X", which makes 17 bytes, so that passes too. the X just goes into the next block, and because ECB encrypts every block on its own, it doesn't affect the first block. so i only compare the first 16 bytes of the guess ciphertext with the target block. for example, in the first round i send 9 A's, so the first block becomes AAAAAAAAAnite{?? and i keep trying AAAAAAAAAnite{aa, AAAAAAAAAnite{ab and so on until the blocks match. once the flag gets longer than one block, the target is no longer block 0, so i calculate where it ends with end = len(prefix) + len(flag) + 2 and slice [end-16:end]. for the guess i always use the last 14 bytes of prefix + flag. the charset given was [-_A-Da-z0-4] plus } for the end, which is 38 characters, so each round is at most 38 x 38 = 1444 tries. the flag is 49 characters, 5 are already known and 5 + 2 x 22 = 49, so it takes 22 rounds and the last pair ends with }. i wrote the solve script using pwntools, tested it locally against the sample secret.py and got back nite{dddd...333}. then i ran it on the remote server, which gave me the real flag. i'll be honest, i did use a little ai for this since i did not know how to send inputs from python so the encrypt function was kinda written by ai.

- code
```
from pwn import remote

conn = remote("20.244.104.251", 4590)

chars = b"abcdefghijklmnopqrstuvwxyzABCD01234-_}"
flag = b"nite{"


def encrypt(message):
    conn.recvuntil(b"input in hex:")
    conn.sendline(message.hex().encode())
    return bytes.fromhex(conn.recvline().decode().strip())


while len(flag) < 49:
    prefix = b"A" * ((14 - len(flag)) % 16)
    end = len(prefix) + len(flag) + 2
    target = encrypt(prefix)[end - 16:end]
    known = (prefix + flag)[-14:]

    for a in chars:
        for b in chars:
            pair = bytes([a, b])

            # 16-byte guessed block + X = odd-length input.
            if encrypt(known + pair + b"X")[:16] == target:
                break
        else:
            continue
        break
    else:
        raise ValueError("No matching pair found")

    flag += pair
    print(flag.decode(), flush=True)

conn.close()
```

## New Concepts 
- what is AES and what a block cipher is
- what is ECB mode and why the same plaintext block always gives the same ciphertext block
- what is padding and why plaintext has to be a multiple of 16 bytes
- the byte at a time attack on ECB
- using pwntools remote(), recvuntil(), sendline() and recvline() to talk to the server

## Tangents
- when i initially opened the challenge file and saw the AES.new() function, i directly started learning about what AES is and how it functions. i spent a quite a few hours on it after which i realized in ctfs, we cant really follow the steps of encryption back to get the plain text, we have to find flaws in how it has been implemented to solve challenges
- i looked online for how to solve these aes ecb challenges and then through youtube videos i understood the entire process. the most helpful video was this - "https://www.youtube.com/watch?v=SLeTFY40PZQ&t=906s&pp=ygUZYWVzIGVjYiBvcmFjbGUgY2hhbGxlbmdlcw%3D%3D"