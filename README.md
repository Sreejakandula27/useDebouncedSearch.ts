# useDebouncedSearch.ts
import { useEffect, useState } from "react";

/**
 * Custom React hook for debouncing search input.
 * Waits for the user to stop typing before triggering a search callback.
 */
export function useDebouncedSearch<T>(
  value: T,
  delay = 300,
  onSearch: (v: T) => void
) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      if (value !== debouncedValue) {
        setDebouncedValue(value);
        onSearch(value);
      }
    }, delay);

    return () => clearTimeout(handler);
  }, [value, delay, debouncedValue, onSearch]);

  return debouncedValue;
}

