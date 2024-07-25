**Изогласс				ЭкооОкна**

Виды продукции
  type = 5 - стекло
  type = 6 - рамки
  type = 8 - обработки

Стёкла[Product, type = 5]		Вставки + xxxx???? [cat.inserts в WBCore]
   [ProductSectorManufact]              

Производств.Участок[SectorManufact]	Этапы производства[cat.workcentre_kinds]

Материалы[Material]			Номенклатура+характеристика+xxxx [cat.nom + cat.characteristics]
Обработки[Product, type = 8]		Расширение тех операций [----]
Заказ[Task]				Заказ/Расчёт[doc.calc_order]
  Позиции [Project]			  Продукция[doc.calc_order_production]
    Состав Позиции [ProjectItem]            Характеристика[cat.characteristics]
    (стекло, рамка, вид обработки)		Конструкции
						Координаты
						Спецификация заполнений
						Параметры
						Вставки
						Спецификация


