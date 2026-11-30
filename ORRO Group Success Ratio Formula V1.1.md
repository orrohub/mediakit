# ORRO Group Success Ratio Formula V1.1

$$\text{Success Ratio} = \left( 
  M \times 0.40 + 
  I \times 0.25 + 
  E \times 0.20 + 
  T \times 0.15 
\right)$$

Where each component is clamped between 0 and 100:

## 1. Member Growth Score ($M$)

$$M = \min\left(100,\ \left(\frac{\text{Official Members}}{\text{Days Active}} \div 0.35\right) \times 100 \times Q\right)$$

$Q = 1.1$ if Average Member Trust ≥ 40
$Q = 1.0$ otherwise

## 2. Influencer Score ($I$)

$$I = \min\left(100,\ \left(\frac{\text{Influencers}}{\text{Days Active}} \div 0.15\right) \times 100\right)$$

## 3. Engagement Score ($E$)

$$E = \min\left(100,\ \left(\frac{\text{Average Daily Views}}{40}\right) \times 100\right)$$

## 4. Trust Score ($T$)

$$T = \text{Average Member Trust Ratio}\quad (0\text{–}100)$$

Final result is rounded to the nearest integer and constrained to the range $[0, 100]$.
