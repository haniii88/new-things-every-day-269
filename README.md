function dailyLog251() {
  const returns = [
    "accepted",
    "rejected",
    "accepted",
    "pending",
    "accepted",
    "rejected",
    "accepted",
    "pending",
    "accepted",
    "rejected"
  ];

  const total = returns.length;

  const accepted = returns.filter(
    item => item === "accepted"
  ).length;

  const rejected = returns.filter(
    item => item === "rejected"
  ).length;

  const pending = returns.filter(
    item => item === "pending"
  ).length;

  console.log("Daily Product Returns Report");
  console.log("----------------------------");
  console.log(`Total Returns: ${total}`);
  console.log(`Accepted: ${accepted}`);
  console.log(`Rejected: ${rejected}`);
  console.log(`Pending: ${pending}`);
  console.log(`Acceptance Rate: ${(accepted / total * 100).toFixed(1)}%`);
}

dailyLog251();
