# Aviation Accidents Analysis (1983–2023)

## Overview
This project analyzes aviation accident data (1983–2023) to evaluate **aircraft safety performance**.  
The client — an airline/aircraft insurer — is interested in identifying **makes/models** that exhibit:
- Low rates of **aircraft destruction**  
- Low likelihood of **fatal or serious passenger injuries**  

The analysis separates **small aircraft (≤20 passengers)** from **large commercial/passenger aircraft (>20 passengers)** to provide tailored recommendations.  
We also examine **two additional risk factors** — **weather conditions** and **purpose of flight** — to highlight contextual influences on accident outcomes.  

---

## Key Metrics
- **Destruction Rate** → proportion of accidents where the aircraft was completely destroyed.  
- **Fatal/Serious Injury Fraction** → percentage of people onboard fatally or seriously injured in an accident.  
- Results filtered to ensure **robustness** (≥10–20 accidents per make/model).  

---

## Findings

### 1. Aircraft Size
- **Large Aircraft (>20 passengers)**  
  - Very low mean fatal/serious injury fractions.  
  - Major manufacturers (*Boeing, Airbus, Embraer*) performed best.  
  - Most accidents resulted in little/no passenger harm, though rare catastrophic events exist.  

- **Small Aircraft (≤20 passengers)**  
  - Much greater variability in injury outcomes.  
  - Safer performers included *Cessna, Beech, Mooney*.  
  - However, small planes showed **higher destruction rates** and more severe injury distributions overall compared to large aircraft.  

---

### 2. Weather Conditions
- **VMC (Visual Meteorological Conditions):** most common accidents, lowest injury/destruction rates.  
- **IMC (Instrument Meteorological Conditions):** less frequent, but significantly higher injury and destruction rates.  
- **Unknown:** reflects reporting gaps; averages fell between VMC and IMC.  
- **Conclusion:** Poor weather (IMC) substantially increases the severity of accidents.  

---

### 3. Purpose of Flight
- **Personal/Instructional flights:** highest injury and destruction rates.  
- **Business/Corporate flights:** moderate safety performance.  
- **Scheduled Air Carrier flights:** lowest injury/destruction rates, reflecting regulatory oversight and robust equipment.  
- **Conclusion:** Accident severity strongly depends on **flight purpose and pilot training/experience**.  

---

## Recommendations
- **For Small Aircraft:** safer options include *Cessna, Beech, and Mooney*, though small-plane accident outcomes remain more variable than large jets.  
- **For Large Aircraft:** *Boeing, Airbus, and Embraer* demonstrate consistently strong safety performance, with low destruction and injury rates.  
- **Risk Factors:** insurers should factor in **weather** (higher risk under IMC) and **purpose of flight** (personal/instructional flights carry more risk) when assessing premiums.  

---

## Conclusion
- Large commercial jets are **statistically safer** in terms of both survivability and passenger outcomes.  
- Certain small-aircraft manufacturers stand out as safer than peers, but overall carry more variability and higher tail risk.  
- External factors — especially **weather** and **purpose of flight** — play critical roles in accident severity and should be incorporated into risk models.  

---
