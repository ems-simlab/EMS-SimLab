# Face Sheet Generator

*Part of [StatChart-Sim](../). Face sheet design by **Anthony Bradway** (Moreno Valley College EMS Program).*

Generates the one-page **face sheet** a nursing home or assisted-living facility sends with a resident: demographics, admission details, code status and advance directives, medical history, allergies, current medications, emergency contacts, and billing and insurance. Fill in the form on the left and the sheet on the right updates as you type. Print it or save it as a PDF.

> ⚠️ **Training use only.** Everything this tool produces is fictional and for simulation/education. It is **not** a real medical record and must never be used for actual patient care or documentation.

---

## 🎯 Simulation Objectives

* **Facility handoffs:** Students practice pulling a history, medication list, allergies and code status from the paperwork that arrives with a patient from a care facility.
* **Code status checks:** The code status and "documents on file" boxes pair with the Legal generator's DNR/POLST forms, so students can check whether the face sheet and the directive agree.

## ⚙️ How it works

* **Choose a facility:** pick a state (all 50 plus DC), then a facility from a list of made-up ones (assisted living, skilled nursing, memory care, rehab, group home, board and care) in real cities in that state, with matching zip codes and area codes. **↻ New list** makes a fresh set, and choosing one fills in the facility name, address and area code, plus the patient's address. California also lists the original Inland Empire facilities. Use **Save to list** to keep a facility in the browser. To change the lists, edit `FACILITIES`, `CITIES` and the word lists near the top of the script. Cities, zips and area codes come from the public USPS zip code list; facility names and street addresses are fictional.
* **Automatic fields** (marked AUTO): facility and cell phones from the area code, using the fictional 555-01xx range; email from the name and birth year (@example.com); an SSN starting 000-, which is never issued; and billing and insurance from the patient's age. Type in a field to use your own value, and **↺ Auto** switches it back.
* **Medications** are ticked from the same list as the MARS generator, with dose, route, frequency and indication filled in. Anything not on the list goes in **Other medications**, one per line.
* **Save patient / Open patient** keep patients as files. The current patient is also remembered in your browser.
* **Load example** brings back the William Thornton example patient.
