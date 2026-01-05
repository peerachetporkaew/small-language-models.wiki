Wiki นี้ เอาไว้เก็บรวบรวมคลังความรู้สำหรับการเทรน Small Language Model ทั้งแบบ Pretraining from scratch, continue fine-tuning และ instruction/supervised fine tuning 


**1. คลังข้อมูล Dataset**

รวมรวมข้อมูลเปิดสาธารณะที่ใช้ในการฝึกสอน LLM [Link](https://github.com/peerachetporkaew/small-language-models/wiki/Dataset)

**2. สถาปัตยกรรม Model Architecture**

รายการเปเปอร์ รายงานเชิงเทคนิคต่าง ๆ เกี่ยวกับสถาปัตยกรรมใหม่ ๆ ด้าน Generative AI (โดยเฉพาะด้าน Text) [Link](https://github.com/peerachetporkaew/small-language-models/wiki/LLM-Architectures)

**3. องค์ความรู้ในการฝึกสอน Training/Fine-tuning technique**

รวมเทคนิคการฝึกสอน LLM แบบต่าง ๆ
* Fine tuning Papers [Link](https://github.com/peerachetporkaew/small-language-models/wiki/Fine%E2%80%90tuning-Paper)
* Task Specific Tuning (Application / Success case) [Link](https://github.com/peerachetporkaew/small-language-models/wiki/Task-Specific-Fine%E2%80%90tuning)
* Thai/SEA languages LLM Pretraining Papers [Link](https://github.com/peerachetporkaew/small-language-models/wiki/Thai-SEA-languages-LLM-Pretraining)

**4. เครื่องมือที่ใช้ในการฝึกสอน Tools/Library**

รวมเครื่องมือสำคัญที่ใช้ในการฝึกสอน [Link](https://github.com/peerachetporkaew/small-language-models/wiki/Tools)

**5. References**

- [A Comprehensive Survey of Small Language Models in the Era of Large Language Models: Techniques, Enhancements, Applications, Collaboration with LLMs, and Trustworthiness](https://dl.acm.org/doi/10.1145/3768165)
- [DataComp-LM: In search of the next generation of training sets for language models](https://arxiv.org/abs/2406.11794)
---

เป้าหมายของ SLM (โดยมีจำนวน Parameter ไม่เกิน 8B) ที่จะพัฒนาคือสามารถรันบน CPU / Consumer-level GPU / Edge device ได้ 