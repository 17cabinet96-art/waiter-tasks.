
function testSchedule() {
  const id = '1u4ijKkZzGX1As6YCDUjZgmRA4u8qTEZS';
  const ss = SpreadsheetApp.openById(id);
  const today = Utilities.formatDate(
    new Date(), 'Europe/Moscow', 'dd.MM'
  );

  const employees = new Set();
  let found = false;

  for (const sheet of ss.getSheets()) {
    if (!/^Декабрь\s*[12]$/i.test(sheet.getName())) continue;

    const data = sheet.getDataRange().getDisplayValues();
    const col = data[0].findIndex(
      value => value.trim() === today
    );

    if (col === -1) continue;
    found = true;

    for (let i = 2; i < data.length; i++) {
      const name = data[i][1].trim();
      const shift = data[i][col].trim();

      if (name && /^0?9(?::00)?\s*\//.test(shift)) {
        employees.add(name);
      }
    }
  }

  if (!found) {
    throw new Error('Дата не найдена: ' + today);
  }

  Logger.log('Дата: ' + today);
  Logger.log('Сотрудников на 09:00: ' + employees.size);
  Logger.log([...employees].join('\n'));
}
