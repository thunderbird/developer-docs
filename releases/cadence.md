## Thunderbird Release Cadence

### Thunderbird Release Train Model

Thunderbird follows a release train model to ensure timely and predictable releases. This approach allows for regular feature rollouts, stability improvements, and bug fixes.

### General Release Cadence
The general release cadence consists of 2-week cycles, with each branch corresponding to a specific release channel. Each branch, starting from main, is based on the previous branch.

![](../.gitbook/assets/tb-channels.png)

---

### **Release Channels**

#### **Thunderbird Daily**
- **Release Timeline**: A new major version of Thunderbird Daily begins every 2 weeks.
- **Releases**: Thunderbird Daily is automatically released on a daily basis from main.

#### **Thunderbird Beta**
- **Release Timeline**:
  - A new major version of Thunderbird Beta begins every 2 weeks.
  - 2 weeks after Daily starts for a new version, main is merged into beta.
- **Releases**: Thunderbird Beta for this version is released twice per week.
  - **Beta 1**: Includes the merged code.
  - **Beta 2 and above**: Include any new uplifts.

#### **Thunderbird Release**
- **Release Timeline**:
  - A new major version of Thunderbird Release begins every 2 weeks.
  - The following week after Beta starts for a new version, beta is merged into release.
- **Releases**: Thunderbird Release is released every 2 weeks.

#### **Thunderbird ESR (Extended Support Release)**
- **Release Timeline**: The code from the release branch is merged into esr\<version\> once a year.
- **Releases**: Thunderbird ESR is released every year, typically in July, with point releases as needed every 2 weeks.

---

### **Sample Release Timeline for Thunderbird 160**

| Milestone                                | Date          |
|------------------------------------------|---------------|
| Thunderbird 160.0a1 starts               | Oct 8         |
| Thunderbird merge 160.0a1 main → beta    | Oct 22        |
| Thunderbird 160.0b1                      | Oct 26        |
| Thunderbird 160.0b2                      | Oct 28        |
| Thunderbird 160.0b3                      | Nov 2         |
| Thunderbird 160.0b4                      | Nov 4         |
| Thunderbird merge 160.0b4 beta → release | Nov 4         |
| Thunderbird 160.0                        | Nov 10        |
| Thunderbird 160.0.1                      | Nov 17        |

---

### **Thunderbird Milestones Calendar**
You can view Thunderbird release milestones on the [Thunderbird Release Calendar](https://calendar.google.com/calendar/u/0/embed?src=c_f7b7f2cea6f65593ef05afaf2abfcfb48f87e25794468cd4a19d16495d17b6d1@group.calendar.google.com).

