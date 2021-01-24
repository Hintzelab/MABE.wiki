The entropy functions provide the low-level tools for calculating Shannon entropy. They rely on [TimeSeries](TimeSeries).<BR><BR>
Entropytools exist in the ENT:: namespace. To call them use:
```bash
ENT::Entropy(X);
```
<BR><BR>
### Entropy Functions
```bash
double Entropy(const TS::intTimeSeries& X);<BR>
```
return the entropy of X<BR>
<BR>
```bash
double MutualEntropy(const TS::intTimeSeries& X, const TS::intTimeSeries& Y);<BR>
```
return the mutual entropy of X and Y. Note that Mutual Entroy, Shared Entropy and Information are all the same thing<BR>
Entropy(X) + Entropy(Y)) - Entropy(TS::Join(X, Y)<BR>
<BR>
```bash
double ConditionalEntropy(const TS::intTimeSeries& X, const TS::intTimeSeries& Y);<BR>
```
return the conditional entropy of X and Y; that is the entropy of X after the entropy explained by Y is removed<BR>
Entropy(X) - MutualEntropy(X, Y)<BR>
<BR>
```bash
double ConditionalMutualEntropy(const TS::intTimeSeries& X, const TS::intTimeSeries& Y, const TS::intTimeSeries& Z);<BR>
```
return the conditional Mutual entropy; that is the information shared by X and Y after the entropy explained by Z is removed<BR>
Entropy(TS::Join(X, Z)) + Entropy(TS::Join(Y, Z)) - (Entropy(Z) + Entropy(TS::Join({ X, Y, Z })))<BR>

