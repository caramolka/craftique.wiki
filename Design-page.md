Create **Brand**.
Brand can be archived or deleted.
Brand has _BrandID_, _BrandName_, _BrandDescription_.
Brand can have **BrandColors** common for all Brand Yarns.
BrandColor has _ColorPicture_.

Brand has **Yarns**.
Yarn has _YarnId_, _YarnName_, _YarnWeight_, _YarnDescription_, _YarnPicture_, _YarnPrice_.

Yarn has **Colors**.
If Brand has colors, each Brand Yarn has all Brand Colors. 
Otherwise, each Yarn has it's own unique **YarnColors**.
YarnColor has _ColorPicture_.





 